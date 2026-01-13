---
tags: ["#dashboard"]
cssclass: dashboard
updated: {{date}}
---

# 📊 Dashboard

**Your Daily Command Center**

---

## 🚀 Quick Links

- [[INDEX]] - Navigation hub
- Press `Cmd + 0` - Today's daily note
- [[Todos]] - Action items
- [[Inbox/Quick Captures]] - Quick captures

---

## ✅ Action Items

### Due Today
```dataview
TASK
WHERE !completed
  AND contains(file.path, "Todos")
  AND contains(text, "{{date:YYYY-MM-DD}}")
LIMIT 10
```

*If Dataview not installed, manually check [[Todos]]*

### All Incomplete Actions
```dataview
TASK
WHERE !completed AND contains(file.path, "Todos")
LIMIT 15
```

*If Dataview not installed, manually check [[Todos]]*

---

## 📅 This Week's Activity

### Recent Daily Notes
```dataview
TABLE WITHOUT ID
  file.link as "Day",
  day_of_week as "Weekday"
FROM "Days"
WHERE file.cday >= date(today) - dur(7 days)
SORT file.name DESC
LIMIT 7
```

*If Dataview not installed, browse `Days/` folder*

### Recent Meetings
```dataview
TABLE WITHOUT ID
  file.link as "Meeting",
  date as "Date"
FROM "Meetings"
WHERE file.cday >= date(today) - dur(7 days)
SORT file.name DESC
LIMIT 10
```

*If Dataview not installed, browse `Meetings/` folder*

---

## 🎯 Active Work

### Areas
Quick links to your ongoing responsibilities:
- [[Areas/README]] - What are Areas?

*Add your Areas here as you create them*

### Projects
```dataview
TABLE status, updated
FROM "Projects"
WHERE status != "completed" AND status != "archived"
SORT updated DESC
```

*If Dataview not installed, browse `Projects/` folder*
*No projects yet? See [[Projects/README]] to start one*

---

## 🗺️ Navigation Hubs (MOCs)

Quick access to your Maps of Content:
- [[MOCs/README]] - What are MOCs?

*Add your MOCs here as you create them*

---

## 🔥 Recent Updates (Last 7 Days)

```dataview
TABLE WITHOUT ID
  file.link as "Note",
  file.mtime as "Modified"
FROM ""
WHERE file.mtime >= date(today) - dur(7 days)
  AND file.name != "Dashboard"
  AND !contains(file.path, ".obsidian")
SORT file.mtime DESC
LIMIT 15
```

*If Dataview not installed, use Search or Graph View to find recent notes*

---

## 💡 Recent Insights

```dataview
LIST
FROM #insight
WHERE file.mtime >= date(today) - dur(14 days)
SORT file.mtime DESC
LIMIT 10
```

*Tag important insights with #insight to see them here*

---

## ⚠️ Open Questions

```dataview
LIST
FROM #question
WHERE file.mtime >= date(today) - dur(14 days)
SORT file.mtime DESC
LIMIT 10
```

*Tag open questions with #question to track them*

---

## 🎯 Decisions Made

```dataview
LIST
FROM #decision
WHERE file.mtime >= date(today) - dur(14 days)
SORT file.mtime DESC
LIMIT 10
```

*Tag decisions with #decision for easy reference*

---

## 📌 People & Relationships

```dataview
TABLE role
FROM "People"
SORT file.name
LIMIT 15
```

*Track important relationships in `People/` folder*

---

## 📚 Inbox Status

```dataview
LIST
FROM "Inbox"
WHERE file.name != "README" AND file.name != "Quick Captures"
SORT file.ctime DESC
```

**Inbox items:**
- Check [[Inbox/Quick Captures]] for items to process
- **Goal:** Empty inbox within 24-48 hours

---

## 🧹 System Maintenance

### Notes Without Tags
```dataview
TABLE file.tags
FROM ""
WHERE length(file.tags) = 0
  AND !contains(file.path, ".obsidian")
  AND file.name != "Dashboard"
  AND !contains(file.path, "Templates")
LIMIT 10
```

*Consider adding tags during weekly review*

### Orphaned Notes
Use Graph View (`Cmd + G`) to identify notes with no connections.

---

## 📈 Vault Statistics

```dataview
TABLE WITHOUT ID
  file.folder as "Folder",
  length(rows) as "Notes"
FROM ""
WHERE !contains(file.path, ".obsidian")
GROUP BY file.folder
SORT length(rows) DESC
```

---

## 🎨 Daily Workflow Reminder

**Morning (5 min):**
1. `Cmd + 0` - Open today
2. Review yesterday's "Tomorrow's Priorities"
3. Set today's 3 priorities
4. Check action items (above)

**Evening (10 min):**
1. Mark completions
2. Extract actions to [[Todos]]
3. Link insights to [[Areas/]]
4. Set tomorrow's priorities

**Weekly (Friday, 30 min):**
1. Review this dashboard
2. Review daily notes
3. Update [[Areas/]]
4. Clean [[Todos]]
5. Process [[Inbox/Quick Captures]]

See [[Workflows]] for detailed workflows.

---

## 🔗 Quick Navigation

**Core Files:**
[[INDEX]] | [[START HERE]] | [[Todos]] | [[README]]

**Methodology:**
[[PARA Explained]] | [[MOC Guide]] | [[Workflows]]

**Reference:**
[[Quick Reference]] | [[Templates/]] folder

---

*This dashboard uses Dataview queries to auto-update. If queries don't work, you haven't installed Dataview plugin yet (optional). Manual navigation still works perfectly!*

**Refresh:** Press `Cmd + R` to reload queries.
