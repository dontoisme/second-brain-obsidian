---
tags: ["#guide", "#workflow"]
updated: {{date}}
---

# Workflows Guide

**Complete guide to daily, weekly, and specialized workflows**

---

## 📅 Daily Workflows

### Morning Routine (5 minutes)

**Goal:** Set up for a productive day

1. **Open Today's Note**
   ```
   Press: Cmd + 0
   ```

2. **Review Yesterday**
   - Open yesterday's note
   - Check "Tomorrow's Priorities"
   - Copy unfinished items forward

3. **Set Today's Focus (3 priorities)**
   ```markdown
   ## 🎯 Today's Focus
   - [ ] [Most important - non-negotiable]
   - [ ] [Second priority]
   - [ ] [Third if time allows]
   ```

4. **Check Action Items**
   - Open [[Dashboard]]
   - Review items due today
   - Note any critical deadlines

5. **Scan Calendar**
   - What meetings are scheduled?
   - Any preparation needed?
   - Time blocks available for deep work?

**Output:** Clear priorities and readiness for the day

---

### During the Day

#### Quick Capture
**When:** Throughout the day
**Time:** 30 seconds per capture

**Method 1: In Today's Note**
```
1. Press: Cmd + 0
2. Add under: ## 📝 Notes
3. Write: - Your thought/observation
4. Continue working
```

**Method 2: To Inbox (if location unclear)**
```
1. Open: [[Inbox/Quick Captures]]
2. Add: - **[HH:MM]** Your note
3. Process during evening review
```

**Key:** Capture fast, organize later

---

#### Meeting Capture

**Quick Meeting (< 30 min, few notes)**
```
In today's note under ## 📅 Meetings:

### 10:00am - Meeting Title
- Key point discussed
- Decision made
- **Action:** [Task] - add to [[Todos]]
```

**Important Meeting (needs full notes)**
```
1. Create: Meetings/YYYYMMDD - Meeting Title.md
2. Press: Cmd + Alt + T
3. Select: "Meeting Notes" template
4. Fill sections during meeting
5. Link from today's note
```

**After Meeting:**
```
1. Add action items to [[Todos]]
2. Extract decisions to [[Areas/]]
3. Note key insights with #insight tag
4. Link to relevant [[Projects/]] or [[MOCs/]]
```

---

#### Action Item Capture

**When something is assigned:**
```
Option 1 - Direct to Todos:
1. Open [[Todos]]
2. Add to appropriate section
3. Include: Task, Owner, Due, Source link

Option 2 - In Daily Note:
1. Add to ## ✅ Completed section as [ ]
2. Move to [[Todos]] during evening review
```

---

### Evening Routine (10 minutes)

**Goal:** Close out the day cleanly

**1. Mark Completions (2 min)**
```markdown
## ✅ Completed
- [x] Task you completed
- [x] Another completed task
```

**2. Extract Action Items (3 min)**
- Scan today's note for new commitments
- Check meeting notes for actions
- Add all to [[Todos]] with context

**3. Link Key Insights (2 min)**
```markdown
## 💡 Insights & Learnings
- Discovery about [topic] - relates to [[Areas/Area Name]]
```

Then:
```
1. Open that [[Areas/]] note
2. Add: - YYYY-MM-DD: Insight from [[Days/YYYYMMDD]]
3. Creates bidirectional link
```

**4. Set Tomorrow's Priorities (2 min)**
```markdown
## Tomorrow's Priorities
- [ ] [Carry forward if unfinished]
- [ ] [Important meeting prep]
- [ ] [Critical deadline]
```

**5. Quick System Check (1 min)**
- [ ] Meetings captured?
- [ ] Actions in [[Todos]]?
- [ ] Tomorrow planned?
- [ ] Inbox under 5 items?

**Output:** Clean closure, clear plan for tomorrow

---

## 🗓️ Weekly Workflows

### Weekly Review (Friday, 30 minutes)

**Goal:** Maintain system health, extract insights, plan ahead

**Complete Checklist:**

**1. Review Dashboard (2 min)**
```
1. Open [[Dashboard]]
2. Scan "Recent Activity"
3. Note any patterns
4. Check system health indicators
```

**2. Review Daily Notes (10 min)**
```
For Monday-Friday:
1. Open each day's note
2. Look for:
   - Recurring themes
   - Unextracted insights
   - Missed action items
   - Important decisions

Note patterns:
- What dominated your time?
- What surprised you?
- What needs attention?
```

**3. Update Areas (8 min)**
```
For each active Area:
1. Open [[Areas/Area Name]]
2. Ask:
   - What did I learn this week?
   - Were any decisions made?
   - Is status section still accurate?
   - Should I start any projects?
3. Add insights with dates
4. Update current status
```

**4. Clean Todos (5 min)**
```
1. Open [[Todos]]
2. Mark completed items [x]
3. Remove/archive old completed items
4. Update priorities for next week
5. Add any missing due dates
6. Move stale items to "Someday/Maybe"
```

**5. Process Inbox (3 min)**
```
Goal: EMPTY

For each item in [[Inbox/Quick Captures]]:
1. Where does this belong?
   - Project? → Projects/
   - Ongoing? → Areas/
   - Reference? → Resources/
   - Delete? → Delete
2. Add context and links
3. Move to proper location
```

**6. Plan Next Week (2 min)**
```
1. Review upcoming calendar
2. Set weekly goals (3-5)
3. Identify focus areas
4. Block time for priorities
5. Note any prep needed
```

**Optional:** Use [[Templates/Weekly Review]] for structure

**Output:** Clean system, clear priorities, insights captured

---

### Monthly Review (Last Friday, 60 minutes)

**Goal:** Strategic reflection and system maintenance

**1. Review Areas (20 min)**
```
For each Area:
- Still relevant?
- Standards being maintained?
- Projects to start?
- Projects to archive?
```

**2. Review Projects (15 min)**
```
For each Project:
- Status accurate?
- Still has deadline?
- Should be archived?
- Needs more resources?
```

**3. Review MOCs (10 min)**
```
For each MOC:
- Structure still makes sense?
- New notes to add?
- Needs reorganization?
- Still being used?
```

**4. System Maintenance (10 min)**
```
- Archive completed projects
- Delete truly useless notes
- Consolidate similar notes
- Fix broken links
```

**5. Reflection (5 min)**
```
- What worked well this month?
- What should I change?
- New areas to create?
- Old areas to archive?
```

---

## 🎯 Project Workflows

### Starting a New Project

**When:** You commit to a time-bound outcome

**Steps:**
```
1. Create folder: Projects/[Project Name]/
2. Create: Project Brief.md
3. Use template: [[Templates/Project Brief]]
4. Fill in:
   - Goals & success criteria
   - Timeline & milestones
   - Stakeholders
   - First actions
5. Add first actions to [[Todos]]
6. Link from relevant [[Areas/]]
7. Link from relevant [[MOCs/]]
8. Add to [[Dashboard]] active projects
```

**Time:** 15-30 minutes for setup

---

### Weekly Project Check-in

**When:** During weekly review

**For each active project:**
```
1. Update status
2. Check milestones
3. Review blockers
4. Update [[Todos]] with next actions
5. Add project log entry
```

**Time:** 5 minutes per project

---

### Completing a Project

**When:** Success criteria met or project abandoned

**Steps:**
```
1. Mark all success criteria as met
2. Complete project completion checklist
3. Extract insights to [[Areas/]]
4. Document learnings in brief
5. Move to: Archive/Projects/[Project Name]/
6. Update status to "Completed"
7. Note completion date
8. Remove from [[Dashboard]]
9. Update linked [[Areas/]] and [[MOCs/]]
```

**Time:** 15-30 minutes

---

## 📝 Meeting Workflows

### Before Meeting

**Preparation:**
```
1. Review meeting agenda
2. Check related [[Areas/]] or [[Projects/]]
3. Note questions or topics to raise
4. Create meeting note if important
```

---

### During Meeting

**Capture:**
```
For quick meetings:
- Notes in today's note under ## Meetings

For important meetings:
- Use separate meeting note
- Fill template as you go
- Mark action items clearly
- Note decisions with #decision
```

---

### After Meeting

**Processing (5 min):**
```
1. Add action items to [[Todos]]
2. Extract decisions to [[Areas/]]
3. Note key insights
4. Link to relevant [[Projects/]] or [[MOCs/]]
5. Link from today's daily note
6. Share notes if needed
```

---

## 🗺️ MOC Workflows

### Creating a MOC

**When:** You have 10+ related notes on a topic

**Steps:**
```
1. Identify topic needing navigation
2. Search vault for related notes
3. Create: MOCs/[Topic] MOC.md
4. Use template: [[Templates/MOC Template]]
5. Organize notes into categories
6. Add context and descriptions
7. Link from relevant notes back to MOC
8. Add to [[INDEX]] if major MOC
```

**Time:** 20-30 minutes

---

### Maintaining a MOC

**Weekly (during review):**
```
1. Add new notes from this week
2. Update "Recent Activity" section
3. Mark completed projects
4. Add any new insights
5. Reorganize if structure doesn't work
```

**Time:** 2-3 minutes per MOC

---

## 📚 Research Workflows

### Capturing Research

**From articles/papers:**
```
1. Create note in Resources/
2. Include:
   - Source citation
   - Key points (in your words)
   - Relevant quotes
   - How it relates to your work
3. Link to [[Areas/]] or [[Projects/]]
4. Add to relevant [[MOCs/]]
5. Tag appropriately
```

---

### Literature Review

**Building understanding:**
```
1. Collect sources in Resources/
2. Create MOC for the topic
3. Link all sources in MOC
4. Add synthesis notes
5. Identify patterns
6. Document open questions
```

---

## 🔄 Information Processing

### Decision Tree: Where Does This Go?

```
New Information
    │
    ├─ Has deadline? → Projects/
    │
    ├─ Ongoing responsibility? → Areas/
    │
    ├─ Reference material? → Resources/
    │
    ├─ Complete/inactive? → Archive/
    │
    ├─ About a person? → People/
    │
    └─ Not sure? → Inbox/ (process within 48h)
```

---

### From Inbox to PARA

**Processing workflow:**
```
1. Read item in [[Inbox/Quick Captures]]
2. Apply decision tree (above)
3. Determine destination
4. Add context:
   - Why is this important?
   - How does it relate to existing work?
   - What should I do with it?
5. Add links to related notes
6. Move to destination
7. Delete from Inbox
```

---

## 🔗 Linking Workflows

### Bidirectional Linking

**From daily note → Area:**
```
Daily note: "Key insight about [[Areas/Domain]]"
Area note: "- YYYY-MM-DD: Insight from [[Days/YYYYMMDD]]"
```

**Benefits:**
- Navigate both directions
- See context easily
- Build knowledge over time

---

### MOC Linking

**MOC → Notes:**
```
Automatic with [[Note Link]]
```

**Notes → MOC:**
```
Add in relevant notes:
"See [[MOCs/Topic MOC]] for related concepts"
```

---

## ⚙️ System Maintenance

### Daily Maintenance (built into workflows)
- Capture in daily notes
- Process to [[Todos]]
- Link to [[Areas/]]

### Weekly Maintenance (built into weekly review)
- Review and extract from daily notes
- Clean [[Todos]]
- Process [[Inbox/]]
- Update [[MOCs/]]

### Monthly Maintenance
- Archive completed projects
- Review Areas for relevance
- MOC reorganization
- Delete truly useless notes

---

## 🆘 Recovery Workflows

### System Fallen Behind?

**If you've been away or system is messy:**

**Quick Recovery (30 min):**
```
1. Create today's note (Cmd + 0)
2. Brain dump all current concerns
3. Update [[Todos]] with urgents
4. Process [[Inbox/]] - delete or quick-sort
5. Set today's priorities
6. Get back to daily workflow
```

**Full Recovery (2 hours):**
```
1. Quick recovery (above)
2. Review all daily notes since last review
3. Extract key insights to [[Areas/]]
4. Update project statuses
5. Do full weekly review
6. Clean and organize
```

---

## 🎯 Workflow Customization

### Finding Your Rhythm

**Adjust timing:**
- Morning person? Do reviews early
- Night owl? Evening reviews work better
- Adapt to your energy patterns

**Adjust frequency:**
- Daily reviews: Can be 5-15 minutes
- Weekly reviews: Can be 20-60 minutes
- Monthly reviews: Can be skipped if weekly is solid

**Adjust structure:**
- Remove steps that don't add value
- Add steps that address your needs
- Keep what works, change what doesn't

---

## 📊 Workflow Checklists

### Daily Checklist
- [ ] Morning: Cmd + 0, set priorities
- [ ] During: Capture in daily note
- [ ] Evening: Extract actions, link insights, plan tomorrow

### Weekly Checklist
- [ ] Review dashboard
- [ ] Review daily notes
- [ ] Update Areas
- [ ] Clean Todos
- [ ] Process Inbox (empty)
- [ ] Plan next week

### Monthly Checklist
- [ ] Review all Areas
- [ ] Archive completed projects
- [ ] Review and reorganize MOCs
- [ ] System maintenance
- [ ] Reflection and adjustment

---

**Remember:** These are guidelines, not rules. Adapt to fit your life and work style.

**Next:** [[Quick Reference]] for common tasks

---

**Related:**
- [[START HERE]] - Onboarding workflows
- [[PARA Explained]] - Organization system
- [[MOC Guide]] - Navigation strategy
- [[Quick Reference]] - Quick lookups
