---
tags: ["#reference", "#guide"]
updated: {{date}}
---

# Quick Reference

**Fast lookup for common tasks and hotkeys**

---

## ⌨️ Essential Hotkeys

| Hotkey | Command | Use Case |
|--------|---------|----------|
| `Cmd + 0` | Open today's note | **Start every day** |
| `Cmd + O` | Quick switcher | Find any note instantly |
| `Cmd + P` | Command palette | Run any command |
| `Cmd + G` | Graph view | Visualize connections |
| `Cmd + Alt + T` | Insert template | Apply note templates |
| `Cmd + N` | New note | Create new note |
| `Cmd + E` | Toggle edit/preview | Switch view modes |
| `Cmd + ,` | Settings | Open Obsidian settings |
| `Cmd + Shift + F` | Search in all files | Full-text search |

---

## 🎯 Common Tasks

### Start Your Day
```
1. Cmd + 0 (open today)
2. Review yesterday's "Tomorrow's Priorities"
3. Set 3 priorities for today
4. Check [[Dashboard]] for action items
```
**Time:** 5 minutes

---

### Capture a Quick Thought
**Option 1:** In today's note
```
Cmd + 0 → Add to ## 📝 Notes section
```

**Option 2:** To inbox
```
Open [[Inbox/Quick Captures]] → Add item
```
**Time:** 30 seconds

---

### Create a Meeting Note
```
1. New note in Meetings/
2. Name: YYYYMMDD - Meeting Title
3. Cmd + Alt + T → Select "Meeting Notes"
4. Fill during meeting
5. Link from today's note
```
**Time:** 1-2 minutes setup

---

### Add Action Item
```
1. Open [[Todos]]
2. Add to appropriate section
3. Include: Task, Owner, Due, Source
```
**Time:** 1 minute

---

### Extract Insight to Area
```
1. Note insight in daily note with #insight
2. Open relevant [[Areas/Area Name]]
3. Add: "- YYYY-MM-DD: Insight from [[Days/YYYYMMDD]]"
4. Creates bidirectional link
```
**Time:** 2 minutes

---

### Start a New Project
```
1. Create: Projects/[Project Name]/
2. Create: Project Brief.md
3. Cmd + Alt + T → "Project Brief" template
4. Fill sections
5. Add to [[Todos]]
6. Link from [[Areas/]] and [[MOCs/]]
```
**Time:** 15-20 minutes

---

### Process Your Inbox
```
1. Open [[Inbox/Quick Captures]]
2. For each item: Determine destination
3. Add context and links
4. Move to proper location
5. Goal: Empty within 24-48 hours
```
**Time:** 5-10 minutes

---

### Do Weekly Review
```
1. Review [[Dashboard]]
2. Review all daily notes (Mon-Fri)
3. Update [[Areas/]] with insights
4. Clean [[Todos]]
5. Process [[Inbox/]] to empty
6. Plan next week
```
**Time:** 30 minutes (Friday)

---

## 📁 Where Things Go

### Decision Tree

| If It's... | It Goes To... | Why |
|------------|---------------|-----|
| Has a deadline or specific end | **Projects/** | Time-bound outcome |
| Ongoing responsibility | **Areas/** | No end date, standard to maintain |
| Reference material | **Resources/** | Might need later |
| Complete or inactive | **Archive/** | Done but keep for history |
| About a person | **People/** | Relationship notes |
| Not sure yet | **Inbox/** | Process within 48 hours |

---

## 🗂️ Folder Structure

```
SecondBrainGuide/
├── Days/              ← Daily notes (Cmd + 0)
├── Meetings/          ← Meeting notes
├── Inbox/             ← Quick captures (process fast)
├── Projects/          ← Time-bound work
├── Areas/             ← Ongoing responsibilities
├── Resources/         ← Reference materials
├── Archive/           ← Completed/inactive
├── MOCs/              ← Navigation hubs
├── People/            ← Relationship notes
└── Templates/         ← Note templates
```

---

## 🏷️ Common Tags

| Tag | Use | Example |
|-----|-----|---------|
| `#daily` | Daily notes | Auto-added by template |
| `#meeting` | Meeting notes | All meetings |
| `#area` | Area notes | Ongoing responsibilities |
| `#project` | Project notes | Time-bound work |
| `#moc` | Maps of Content | Navigation hubs |
| `#insight` | Key learnings | Extract during review |
| `#decision` | Decisions made | Important choices |
| `#question` | Open questions | Needs answering |
| `#action` | Action items | Track in [[Todos]] |

---

## 🔗 Linking Patterns

### From Daily Note
```markdown
Key insight about [[Areas/Domain Knowledge]]
Discussed in meeting: [[Meetings/20250115 - Planning]]
Related to project: [[Projects/Active Project]]
```

### In Area Note
```markdown
- 2025-01-15: Discovery from [[Days/20250115]]
- 2025-01-12: Decision in [[Meetings/20250112 - Review]]
```

### In MOC
```markdown
## Key Concepts
- [[Concept A]] - Links to more
- [[Concept B]] - Related ideas

## Active Work
- [[Projects/Project 1]]
- [[Areas/Area 1]]
```

---

## 📊 File Naming Conventions

| Type | Format | Example |
|------|--------|---------|
| Daily Note | `YYYYMMDD` | `20250115` |
| Meeting | `YYYYMMDD - Title` | `20250115 - Team Planning` |
| Area | `Area Name` | `Product Strategy` |
| Project | `Project Name` | `Mobile App Launch` |
| MOC | `Topic MOC` | `Product MOC` |
| Resource | `Title` or `Category/Title` | `Research/User Study 2024` |

---

## ⏱️ Time Expectations

| Task | Time | Frequency |
|------|------|-----------|
| Morning routine | 5 min | Daily |
| Evening routine | 10 min | Daily |
| Quick capture | 30 sec | As needed |
| Meeting notes | 5 min | Per meeting |
| Process inbox | 5-10 min | Daily/Weekly |
| Weekly review | 30 min | Friday |
| Monthly review | 60 min | Last Friday |
| Project setup | 15-30 min | As needed |

---

## 🔍 Finding Things

### By Method

| Want to Find | Method | Hotkey |
|--------------|--------|--------|
| Specific note by name | Quick switcher | `Cmd + O` |
| Text within notes | Search | `Cmd + Shift + F` |
| Recent activity | Dashboard | Open [[Dashboard]] |
| Related notes | Graph view | `Cmd + G` |
| Notes by tag | Tag pane | Click tag |
| Today's work | Daily note | `Cmd + 0` |

### By Location

| Looking For | Check |
|-------------|-------|
| Action items | [[Todos]] |
| Recent work | [[Dashboard]] |
| Ongoing topics | [[Areas/]] |
| Active projects | [[Projects/]] |
| Reference docs | [[Resources/]] |
| Navigation | [[INDEX]] or [[MOCs/]] |
| Yesterday's notes | [[Days/]] folder |

---

## 🔄 Review Checklists

### Daily (Morning - 5 min)
- [ ] `Cmd + 0` - Open today
- [ ] Review yesterday's tomorrow section
- [ ] Set 3 priorities
- [ ] Check [[Dashboard]] for actions

### Daily (Evening - 10 min)
- [ ] Mark completions
- [ ] Extract actions to [[Todos]]
- [ ] Link insights to [[Areas/]]
- [ ] Set tomorrow's priorities
- [ ] Check inbox <5 items

### Weekly (Friday - 30 min)
- [ ] Review dashboard
- [ ] Review daily notes (Mon-Fri)
- [ ] Update [[Areas/]] with insights
- [ ] Clean [[Todos]]
- [ ] Process [[Inbox/]] to empty
- [ ] Plan next week

---

## 🆘 Quick Fixes

### "I can't find a note"
```
1. Cmd + O → Type partial name
2. Or: Cmd + Shift + F → Search content
3. Or: Check [[Dashboard]] recent files
4. Or: Cmd + G → Graph view
```

### "My daily note doesn't auto-create"
```
1. Settings → Daily Notes
2. Check: Location = Days/
3. Check: Format = YYYYMMDD
4. Check: Template = Templates/Daily Note.md
```

### "I'm overwhelmed"
```
1. Cmd + 0 → Create today's note
2. Brain dump everything
3. Pick 3 priorities
4. Ignore everything else for now
5. Return to basic daily workflow
```

### "System is messy"
```
1. Process [[Inbox/]] - empty it
2. Update [[Todos]] - what's actually urgent?
3. Do shortened weekly review
4. Get back to daily workflow
5. System cleans up naturally
```

### "I forgot the workflow"
```
1. Read [[START HERE]] for phases
2. Check [[Workflows]] for specifics
3. Or just: Cmd + 0, set 3 priorities, go
```

---

## 📝 Template Quick Select

| Template | Use For | Location |
|----------|---------|----------|
| Daily Note | Every day | Auto-applied |
| Meeting Notes | Important meetings | Templates/Meeting Notes |
| Area Note | New ongoing responsibility | Templates/Area Note |
| Project Brief | New time-bound work | Templates/Project Brief |
| MOC Template | Navigation hub | Templates/MOC Template |
| Weekly Review | Friday review | Templates/Weekly Review |

**To apply:** `Cmd + Alt + T` → Select template

---

## 🎯 Success Indicators

### Your system is working when:
- ✅ Can find any note in seconds
- ✅ Daily/weekly routines feel natural
- ✅ Insights connecting across notes
- ✅ Action items not slipping through cracks
- ✅ System requires minimal maintenance
- ✅ Trust it enough to stop duplicating elsewhere

### Warning signs:
- ⚠️ Can't find recent notes
- ⚠️ Skipping reviews for multiple weeks
- ⚠️ Inbox perpetually >10 items
- ⚠️ No links between notes
- ⚠️ Forgetting to check it
- ⚠️ System feels like burden

---

## 🔗 More Information

| Topic | See |
|-------|-----|
| Understanding PARA | [[PARA Explained]] |
| Navigation with MOCs | [[MOC Guide]] |
| Detailed workflows | [[Workflows]] |
| Getting started | [[START HERE]] |
| Main navigation | [[INDEX]] |
| Daily command center | [[Dashboard]] |
| Technical details | [[CLAUDE_SETUP_INSTRUCTIONS]] |

---

**Print this page and keep it handy for the first few weeks!**

---

*Updated: {{date}}*
