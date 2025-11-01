# 🚀 Jira Support Dashboard — Pro Edition

Enhanced with:
✅ SLA color thresholds  
✅ QA + Engineering Dependency dashboard sections  
✅ Performance metrics formatting  

---

## 🧭 Status Color Coding (Add to Dashboard Gadgets)
| KPI | Green | Yellow | Red |
|-----|-------|--------|-----|
| SLA Breach Risk | < 5% | 5–10% | > 10% |
| Reopen Rate | < 3% | 3–7% | > 7% |
| Unassigned Criticals | 0 | 1–2 | ≥ 3 |
| Response Delay | < 1h | 1–2h | > 2h |

---

## 🛠 Section Additions for QA & Engineering

### 🔍 QA Quality Signals
| Gadget | JQL | Purpose |
|--------|-----|---------|
| Filter Results → Reopened This Week | `status changed TO Reopened AFTER -7d` | Identify workflow failures |
| Bar Chart → Resolution Time Trends | Any active project filter | Track cycle time improvements |
| Pie Chart → Root Cause Labels | Add custom field | Improve prevention focus |

### 🏗️ Engineering Dependencies
| Gadget | JQL | Purpose |
|--------|-----|---------|
| Two-Dimensional Matrix → Bug Status by Project | Use DEV projects | Bottleneck mitigation |
| Filter Results → Linked Dev Bugs | `issueFunction in linkedIssuesOf("project = DEV AND status != Done", "Relates")` | Track escalations |

---

✅ Recommended layout: SLA + Risk on top, QA Stability center, Eng Dependencies bottom.
