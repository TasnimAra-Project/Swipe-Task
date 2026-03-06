# AI Insight Generation - Technical Deep Dive

## 📋 Overview

The AI insight generation system in SwipeTask uses **rule-based analysis** (not machine learning) to automatically analyze team performance metrics and generate actionable insights. Here's how it works technically:

---

## 🔄 Complete Flow

```
1. Data Collection → 2. Metric Calculation → 3. Risk Analysis → 4. Insight Generation → 5. Storage
```

---

## 1️⃣ Data Collection Phase

**File:** `backend/services/progressService.js` (Lines 16-27)

The system starts by collecting raw data from the database:

```javascript
// Get all tasks for the team
const [tasks] = await db.query(`
    SELECT t.*, ts.submitted_at, ts.submission_text
    FROM tasks t
    LEFT JOIN task_submissions ts ON t.id = ts.task_id
    WHERE t.team_id = ?
`, [teamId]);
```

**What it collects:**
- All tasks assigned to the team
- Task submissions with timestamps
- Task status (pending, in_progress, completed)
- Due dates
- Chat messages (for engagement)
- Team members
- Historical task events

---

## 2️⃣ Metric Calculation Phase

**File:** `backend/services/progressService.js` (Lines 31-36, 108-273)

The system calculates **6 key metrics** from the raw data:

### A. Timeliness (Lines 108-121)
- **What it does:** Calculates % of tasks completed on time
- **How:** Compares `submitted_at` vs `due_date` for completed tasks
- **Formula:** `(onTimeTasks / completedTasks) * 100`

```javascript
calculateTimeliness(tasks) {
    const completedTasks = tasks.filter(t => t.status === 'completed');
    const onTimeCount = completedTasks.filter(t => {
        if (!t.due_date) return true;
        return t.submitted_at <= t.due_date;
    }).length;
    return Math.round((onTimeCount / completedTasks.length) * 100);
}
```

### B. Velocity (Lines 126-134)
- **What it does:** Counts tasks completed per week
- **How:** Filters completed tasks by `updated_at` within week range
- **Output:** Integer (tasks/week)

```javascript
calculateVelocity(tasks, weekStart, weekEnd) {
    const completedInWeek = tasks.filter(t => {
        if (t.status !== 'completed') return false;
        const updatedAt = new Date(t.updated_at);
        return updatedAt >= weekStart && updatedAt <= weekEnd;
    });
    return completedInWeek.length;
}
```

### C. Engagement (Lines 139-177)
- **What it does:** Measures team activity (chat + submissions)
- **How:** Weighted average: Messages (30%) + Submissions (70%)
- **Formula:** `(messageScore * 0.3) + (submissionScore * 0.7)`

```javascript
async calculateEngagement(teamId, weekStart, weekEnd) {
    // Get message count
    const [messages] = await db.query(`
        SELECT COUNT(*) as count 
        FROM messages 
        WHERE team_id = ? AND created_at BETWEEN ? AND ?
    `, [teamId, weekStart, weekEnd]);

    // Get submission count
    const [submissions] = await db.query(`
        SELECT COUNT(DISTINCT ts.id) as count
        FROM task_submissions ts
        JOIN tasks t ON ts.task_id = t.id
        WHERE t.team_id = ? AND ts.submitted_at BETWEEN ? AND ?
    `, [teamId, weekStart, weekEnd]);

    // Normalize and combine
    const messageScore = Math.min((messageCount / (memberCount * 5)) * 30, 30);
    const submissionScore = Math.min((submissionCount / memberCount) * 70, 70);
    return Math.round(messageScore + submissionScore);
}
```

### D. Work Balance (Lines 183-208)
- **What it does:** Measures work distribution fairness using Gini coefficient
- **How:** Calculates Gini coefficient of task submissions per member
- **Range:** 0 (perfect balance) to 100 (maximum imbalance)

```javascript
async calculateWorkBalance(teamId) {
    // Get submission count per member
    const [memberTasks] = await db.query(`
        SELECT u.id, COUNT(ts.id) as submission_count
        FROM team_members tm
        JOIN users u ON tm.user_id = u.id
        LEFT JOIN task_submissions ts ON ts.submitted_by = u.id
        LEFT JOIN tasks t ON ts.task_id = t.id
        WHERE tm.team_id = ? AND t.team_id = ?
        GROUP BY u.id
    `, [teamId, teamId]);

    const submissions = memberTasks.map(m => m.submission_count);
    const gini = this.calculateGini(submissions);
    return Math.round(gini * 100);
}
```

### E. Rework (Lines 233-263)
- **What it does:** Calculates % of tasks with multiple submissions
- **How:** Counts tasks with `COUNT(submissions) > 1`
- **Formula:** `(tasksWithResubmissions / totalTasks) * 100`

```javascript
async calculateRework(tasks) {
    // Count tasks with more than one submission
    const [submissions] = await db.query(`
        SELECT task_id, COUNT(*) as count
        FROM task_submissions
        WHERE task_id IN (?)
        GROUP BY task_id
        HAVING count > 1
    `, [taskIds]);

    return Math.round((submissions.length / tasks.length) * 100);
}
```

### F. Scope Remaining (Lines 268-273)
- **What it does:** Calculates % of incomplete tasks
- **How:** Counts tasks where `status !== 'completed'`
- **Formula:** `(incompleteTasks / totalTasks) * 100`

---

## 3️⃣ Risk Analysis Phase

**File:** `backend/services/progressService.js` (Lines 302-409)

After calculating metrics, the system computes **risk scores** and **risk reasons**:

### A. Risk Score Calculation (Lines 302-328)

The system calculates a **risk score (0-100)** by adding penalties for risky metrics:

```javascript
calculateRiskScore({ timeliness, velocity, engagement, workBalance, rework, scopeRemaining }) {
    let riskScore = 0;

    // Poor timeliness (inverted - low is risky)
    riskScore += (100 - timeliness) * 0.25;  // 25% weight

    // Low velocity
    if (velocity < 2) riskScore += 25;        // High risk
    else if (velocity < 4) riskScore += 10;   // Medium risk

    // Low engagement
    riskScore += (100 - engagement) * 0.20;   // 20% weight

    // Work imbalance
    if (workBalance > 35) riskScore += 20;    // High risk
    else if (workBalance > 25) riskScore += 10; // Medium risk

    // High rework rate
    if (rework > 30) riskScore += 15;
    else if (rework > 15) riskScore += 8;

    // High scope remaining
    if (scopeRemaining > 70) riskScore += 15;
    else if (scopeRemaining > 50) riskScore += 8;

    return Math.min(Math.round(riskScore), 100);
}
```

**Risk Band Assignment (Lines 333-337):**
```javascript
getRiskBand(riskScore) {
    if (riskScore >= 70) return 'red';      // At risk
    if (riskScore >= 40) return 'yellow';   // Needs attention
    return 'green';                          // On track
}
```

### B. Risk Reasons Generation (Lines 342-409)

The system generates **human-readable risk reasons** based on **threshold-based rules**:

```javascript
generateRiskReasons({ timeliness, velocity, engagement, workBalance, rework, scopeRemaining }) {
    const reasons = [];

    // Rule 1: Poor timeliness
    if (timeliness < 60) {
        reasons.push({
            type: 'timeliness',
            severity: 'high',
            message: `Only ${timeliness}% of tasks completed on time`,
            recommendation: 'Review task assignments and provide deadline reminders'
        });
    }

    // Rule 2: Low velocity
    if (velocity < 2) {
        reasons.push({
            type: 'velocity',
            severity: 'high',
            message: `Low completion rate (${velocity} tasks/week)`,
            recommendation: 'Check if team has too many tasks or needs support'
        });
    }

    // Rule 3: Low engagement
    if (engagement < 50) {
        reasons.push({
            type: 'engagement',
            severity: 'medium',
            message: `Low team engagement (${engagement}/100)`,
            recommendation: 'Encourage team communication and collaboration'
        });
    }

    // Rule 4: Work imbalance
    if (workBalance > 35) {
        reasons.push({
            type: 'work_balance',
            severity: 'medium',
            message: `Uneven work distribution across team members`,
            recommendation: 'Redistribute tasks to balance workload'
        });
    }

    // Rule 5: High rework
    if (rework > 30) {
        reasons.push({
            type: 'rework',
            severity: 'low',
            message: `High rework rate (${rework}% of tasks resubmitted)`,
            recommendation: 'Provide clearer task requirements and examples'
        });
    }

    // Rule 6: High scope remaining
    if (scopeRemaining > 70) {
        reasons.push({
            type: 'scope',
            severity: 'high',
            message: `${scopeRemaining}% of tasks still incomplete`,
            recommendation: 'Consider adjusting deadlines or reducing scope'
        });
    }

    return reasons;
}
```

**Key Thresholds:**
- **Timeliness:** < 60% = high risk
- **Velocity:** < 2 tasks/week = high risk
- **Engagement:** < 50/100 = medium risk
- **Work Balance:** > 35% Gini = medium risk
- **Rework:** > 30% = low risk
- **Scope Remaining:** > 70% = high risk

---

## 4️⃣ Insight Generation Phase

**File:** `backend/services/progressService.js` (Lines 501-524)

The system converts **risk reasons** into **structured insights**:

```javascript
async generateInsights(teamId, metrics) {
    const insights = [];
    const riskReasons = JSON.parse(metrics.risk_reasons);  // Parse from JSON

    // Filter only high/medium severity reasons
    for (const reason of riskReasons) {
        if (reason.severity === 'high' || reason.severity === 'medium') {
            insights.push({
                team_id: teamId,
                insight_type: this.mapReasonToInsightType(reason.type),  // Map to insight type
                severity: reason.severity === 'high' ? 'critical' : 'warning',
                title: reason.message,                    // "Only 45% of tasks completed on time"
                description: reason.recommendation,       // "Review task assignments..."
                recommendations: JSON.stringify([reason.recommendation])
            });
        }
    }

    // Store each insight in database
    for (const insight of insights) {
        await this.storeInsight(insight);
    }

    return insights;
}
```

**Insight Type Mapping (Lines 529-539):**
```javascript
mapReasonToInsightType(reasonType) {
    const mapping = {
        'timeliness': 'falling_behind',
        'velocity': 'at_risk',
        'engagement': 'low_engagement',
        'work_balance': 'work_imbalance',
        'scope': 'at_risk',
        'on_track': 'on_track'
    };
    return mapping[reasonType] || 'at_risk';
}
```

---

## 5️⃣ Storage Phase

### A. Metrics Storage (Lines 444-496)

Metrics are stored in `team_metrics` table using **UPSERT pattern**:

```javascript
async storeMetrics(metrics) {
    await db.query(`
        INSERT INTO team_metrics (
            team_id, week_start, week_end, timeliness, velocity, engagement,
            work_balance, rework, scope_remaining, progress_score, risk_score,
            risk_band, risk_reasons, total_tasks, completed_tasks,
            overdue_tasks, active_members
        ) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
        ON DUPLICATE KEY UPDATE
            timeliness = VALUES(timeliness),
            velocity = VALUES(velocity),
            ...
            updated_at = CURRENT_TIMESTAMP
    `, [metrics...]);
}
```

### B. Insights Storage (Lines 544-561)

Insights are stored in `team_insights` table:

```javascript
async storeInsight(insight) {
    await db.query(`
        INSERT INTO team_insights (
            team_id, insight_type, severity, title, description, recommendations
        ) VALUES (?, ?, ?, ?, ?, ?)
    `, [
        insight.team_id,
        insight.insight_type,        // 'falling_behind', 'at_risk', etc.
        insight.severity,             // 'critical', 'warning', 'info'
        insight.title,                // Human-readable message
        insight.description,          // Recommendation
        insight.recommendations       // JSON array
    ]);
}
```

---

## 6️⃣ Retrieval & Display Phase

**File:** `backend/routes/progress.js` (Lines 179-226)

When a teacher views team progress, insights are retrieved:

```javascript
// Get active insights
const [insights] = await db.query(`
    SELECT 
        insight_type,
        severity,
        title,
        description,
        recommendations,
        created_at
    FROM team_insights
    WHERE team_id = ? AND is_active = TRUE
    ORDER BY severity DESC, created_at DESC
`, [teamId]);

// Parse JSON recommendations
const processedInsights = insights.map(i => {
    let parsedRecommendations = [];
    if (i.recommendations) {
        parsedRecommendations = JSON.parse(i.recommendations);
    }
    return {
        ...i,
        recommendations: parsedRecommendations
    };
});
```

**Frontend Display (File:** `frontend/progress-tracker.js` **Lines 375-386):**

```javascript
${data.insights && data.insights.length > 0 ? `
    <div class="insights-list">
        <h3>AI-Generated Insights</h3>
        ${data.insights.map(insight => `
            <div class="insight-item ${insight.severity}">
                <div class="insight-title">${insight.title}</div>
                <div class="insight-description">${insight.description}</div>
                ${insight.recommendations && insight.recommendations.length > 0 ? `
                    <div class="insight-recommendations">
                        <h4>Recommendations:</h4>
                        <ul>
                            ${insight.recommendations.map(rec => `<li>${rec}</li>`).join('')}
                        </ul>
                    </div>
                ` : ''}
            </div>
        `).join('')}
    </div>
` : ''}
```

---

## 🔄 Automation Flow

**File:** `backend/services/cronService.js`

The system runs automatically via **cron jobs**:

```javascript
// Daily job at 2 AM
const dailyProgressJob = cron.schedule('0 2 * * *', async () => {
    await progressService.processAllTeams();
});

// Process all teams
async processAllTeams() {
    const { weekStart, weekEnd } = this.getWeekDates();
    const [teams] = await db.query('SELECT id FROM teams');
    
    for (const team of teams) {
        const metrics = await this.calculateTeamMetrics(team.id, weekStart, weekEnd);
        await this.storeMetrics(metrics);
        await this.generateInsights(team.id, metrics);  // Generate insights
    }
}
```

---

## 🎯 Key Technical Points

### 1. **Rule-Based AI (Not Machine Learning)**
- Uses **predefined thresholds** and **rules**
- No training data or models
- Deterministic (same input = same output)

### 2. **Threshold-Based Analysis**
- Each metric has **specific thresholds** that trigger insights
- Thresholds are **hardcoded** but can be adjusted
- Example: `if (timeliness < 60)` triggers "poor timeliness" insight

### 3. **Weighted Scoring**
- Risk score uses **weighted penalties**
- Different metrics have different **weights** (timeliness: 25%, engagement: 20%, etc.)
- Weights are **configurable** in code

### 4. **JSON Storage**
- Risk reasons stored as **JSON string** in database
- Recommendations stored as **JSON array**
- Parsed when retrieved for frontend

### 5. **Real-time Updates**
- Insights generated **on-demand** when metrics are calculated
- Stored in database for **historical tracking**
- Can be **manually triggered** via API endpoint

### 6. **Severity Levels**
- **Critical:** High severity risks (red band)
- **Warning:** Medium severity risks (yellow band)
- **Info:** Low severity or positive insights

---

## 📊 Data Flow Diagram

```
┌─────────────────┐
│  Raw Data       │
│  (Tasks,        │
│   Submissions,  │
│   Messages)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Metrics        │
│  (6 metrics)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Calculate      │
│  Risk Score     │
│  (0-100)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Risk Reasons   │
│  (Thresholds)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate       │
│  Insights       │
│  (Structured)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Store in DB    │
│  (team_insights)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Display to     │
│  Teacher        │
│  (Frontend)     │
└─────────────────┘
```

---

## 🔧 Customization

### Change Thresholds

Edit `backend/services/progressService.js`:

```javascript
// Change timeliness threshold
if (timeliness < 50) {  // Changed from 60
    // Generate insight
}

// Change velocity threshold
if (velocity < 3) {  // Changed from 2
    // Generate insight
}
```

### Change Risk Weights

Edit `calculateRiskScore` method:

```javascript
// Increase timeliness weight
riskScore += (100 - timeliness) * 0.30;  // Changed from 0.25

// Decrease engagement weight
riskScore += (100 - engagement) * 0.15;  // Changed from 0.20
```

### Add New Insight Types

1. Add new metric calculation
2. Add threshold check in `generateRiskReasons`
3. Add mapping in `mapReasonToInsightType`
4. Update database schema if needed

---

## 🚀 Performance Considerations

1. **Database Indexes:** Indexed on `team_id`, `is_active`, `severity`
2. **Batch Processing:** Processes all teams in loop (can be parallelized)
3. **Caching:** Metrics stored in DB, not recalculated on every request
4. **JSON Parsing:** Recommendations parsed only when retrieved
5. **Query Optimization:** Uses parameterized queries and joins

---

## 📝 Summary

The AI insight generation system works by:

1. **Collecting** raw team data (tasks, submissions, messages)
2. **Calculating** 6 performance metrics (timeliness, velocity, engagement, etc.)
3. **Analyzing** metrics against predefined thresholds
4. **Generating** risk reasons based on threshold violations
5. **Converting** risk reasons into structured insights
6. **Storing** insights in database for retrieval
7. **Displaying** insights to teachers in the frontend

The "AI" is actually **rule-based analysis** using **thresholds and weighted scoring** - no machine learning is involved. This makes it **predictable**, **transparent**, and **easily customizable**.

---

**Status:** ✅ Production Ready  
**Version:** 1.0.0  
**Last Updated:** October 2025

