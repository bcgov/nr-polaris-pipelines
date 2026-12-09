# Polaris Pipeline Smoke Test

This pipeline performs a comprehensive smoke test to validate the Polaris platform integration, including broker JWT credentials, Vault secret access, and Podman containerization.

## Overview

The smoke test covers:
- ✅ Jenkins agent connectivity
- ✅ Broker JWT credential verification
- ✅ Broker intention opening
- ✅ Vault token provisioning
- ✅ Vault secret reading
- ✅ Podman authentication and image execution

## Files in This Directory

### Main Pipeline
- **`Jenkinsfile`** - Main smoke test pipeline that runs on a specified agent label

### Scheduler Jobs
- **`Jenkinsfile.scheduler-sequential`** - Sequential scheduler: runs agents one-by-one with detailed tracking

### Documentation
- **`README.md`** - This file (overview and quick start)

---

## Quick Start

### Run Single Job

```bash
# In Jenkins UI:
1. Click: smoke-test-on-podman-agent
2. Click: Build with Parameters
3. Select agentLabel from dropdown
4. Click: Build
```

### Run All Agents on Environment

```bash
# In Jenkins UI:
1. Click: smoke-test-on-podman-agent-scheduler-sequential
2. Click: Build with Parameters
3. Select environment (development, test, or production)
4. Click: Build
```

---

## Configuration

### Agent Labels by Environment

Agent labels are automatically determined by environment. Configure them in the scheduler files:

**Development Environment:**
```groovy
'development': [
    'dev-agent-1',
    'dev-agent-2'
]
```

**Test Environment:**
```groovy
'test': [
    'test-agent-1',
    'test-agent-2'
]
```

**Production Environment:**
```groovy
'production': [
    'prod-agent-1',
    'prod-agent-2',
    'prod-agent-3'
]
```


---

## Scheduler Job

### Sequential Scheduler (`Jenkinsfile.scheduler-sequential`)

Runs all agents **one-by-one** with detailed results and summary report.

**Use when:** You want detailed tracking and results per agent

**Setup:**
1. Create new Pipeline job: `smoke-test-on-podman-agent-scheduler-sequential`
2. Script Path: `pipelines/polaris-pipeline-smoke-test/Jenkinsfile.scheduler-sequential`
3. Build Triggers: `H 2 * * *` (daily at 2 AM, optional)

**Timeline:**
- 2:00 AM - Scheduler starts
- 2:00 AM - Test runs on agent-1
- 2:10 AM - Agent-1 completes, test runs on agent-2
- 2:20 AM - Agent-2 completes, summary printed
- 2:20 AM - Scheduler completes

---

## Environment Mapping

The scheduler automatically selects agents based on environment:

```
Scheduler Input: environment=development
        ↓
Pipeline determines agents: ['dev-agent-1', 'dev-agent-2']
        ↓
Triggers smoke test on each agent
        ↓
Collects results
        ↓
Displays summary report
```

---

## Usage Examples

### Example 1: Test All Development Agents

```bash
# Manual trigger:
# Job: smoke-test-on-podman-agent-scheduler-sequential
# Parameter: environment = development
# Result: Tests run on dev-agent-1, dev-agent-2
```

### Example 2: Test All Production Agents

```bash
# Manual trigger:
# Job: smoke-test-on-podman-agent-scheduler-sequential
# Parameter: environment = production
# Result: Tests run on prod-agent-1, prod-agent-2, prod-agent-3
```

### Example 3: Run via REST API

```bash
# Trigger scheduler for test environment
curl -X POST \
  -u jenkins-user:token \
  'http://jenkins-url/job/smoke-test-on-podman-agent-scheduler-sequential/buildWithParameters' \
  -F 'environment=test'
```

---

## Customizing Agent Labels

### For Each Environment

Edit the scheduler file:

**File:** `Jenkinsfile.scheduler-sequential`

**Location:** Look for `getAgentLabelsForEnvironment` function

**Example:**
```groovy
def getAgentLabelsForEnvironment(envLong) {
    def agentsByEnv = [
        'development': [
            'your-dev-agent-1',      // ← Change these
            'your-dev-agent-2'       // ← Change these
        ],
        'test': [
            'your-test-agent-1',     // ← Change these
            'your-test-agent-2'      // ← Change these
        ],
        'production': [
            'your-prod-agent-1',     // ← Change these
            'your-prod-agent-2',     // ← Change these
            'your-prod-agent-3'      // ← Change these
        ]
    ]
    return agentsByEnv[envLong] ?: ['any']
}
```

**Save and commit:**
```bash
git add Jenkinsfile.scheduler-sequential
git commit -m "Update agent labels for environments"
git push
```

---

## Troubleshooting

### "No suitable agents" Error

**Problem:** Pipeline can't find the agent label

**Solution:**
1. Verify agent label spelling matches exactly
2. Check agent is online in Jenkins: Manage Nodes
3. Verify agent has required tags/labels

### Job Stuck in Queue

**Problem:** Job waits forever

**Solution:**
1. Check agent connectivity
2. Increase timeout in `options` section
3. Free up disk space on agent

### Wrong Environment Agents Running

**Problem:** Job ran on wrong environment's agents

**Solution:**
1. Verify environment parameter was passed correctly
2. Check scheduler configuration has correct mapping
3. Review console output to see which agents were selected

---

## Parameters

### Main Pipeline (`Jenkinsfile`)

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `envLong` | choice | (from Jenkins) | Environment: development, test, or production |
| `githubRunId` | string | (empty) | External workflow run ID for trigger metadata |
| `agentLabel` | string | (empty) | Jenkins agent label to run on |

## Scheduler Job (`Jenkinsfile.scheduler-sequential`)

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `githubRunId` | string | (empty) | External workflow run ID |
| `environment` | string | development | Environment: development, test, or production |

---

## Schedule Examples

### Daily Testing
```
Cron: H 2 * * *
Meaning: Every day at 2 AM (Jenkins hash for distributed load)
```

### Hourly Testing
```
Cron: 0 * * * *
Meaning: Every hour
```

### Weekly Deep Validation
```
Cron: H 2 * * 0
Meaning: Every Sunday at 2 AM
```

---

## Monitoring

### View Results

1. Go to Jenkins Dashboard
2. Find scheduler job: `smoke-test-on-podman-agent-scheduler-sequential`
3. Click build number
4. Check console output for summary:
   ```
   ============================================
   SMOKE TEST SCHEDULER SUMMARY
   Environment: development
   ============================================
   dev-agent-1: SUCCESS
   dev-agent-2: FAILED
   ============================================
   ```

### View Individual Agent Results

1. Click on scheduler build
2. Under "Downstream builds", click specific smoke test run
3. See full details for that agent

---

## Documentation

| File | Purpose |
|------|---------|
| `README.md` | Overview and quick start (this file) |

---

## Support

### Setup Issues
1. Verify agent labels match your Jenkins instance
2. Check Jenkins Manage Nodes for agent online status
3. Review Jenkins system logs for errors

---

## Summary

✅ **Main Pipeline** - Run smoke test on specific agent  
✅ **Sequential Scheduler** - Test all agents one-by-one with tracking  
✅ **Environment Support** - Different agents for dev/test/prod  
✅ **Easy Configuration** - Change agent labels in scheduler file  

Ready to get started? Configure agent labels above and create Jenkins jobs!
