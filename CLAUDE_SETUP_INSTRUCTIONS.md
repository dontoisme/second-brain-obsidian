# Claude Code: Second Brain Vault Setup Instructions

## Purpose
These compressed instructions allow Claude Code to recreate this PARA+MOC second brain vault structure for any user.

## System Architecture

### Core Principle: PARA Method
**Projects | Areas | Resources | Archive**
- **Projects**: Time-bound outcomes with deadlines
- **Areas**: Ongoing responsibilities without end dates
- **Resources**: Reference materials, documentation, research
- **Archive**: Completed/inactive items from above

### Enhancement: Maps of Content (MOCs)
Navigation hubs that connect related notes across PARA structure

---

## Folder Structure

```
vault-root/
├── Projects/          # Active time-bound work
├── Areas/             # Ongoing responsibilities
├── Resources/         # Reference & documentation
├── Archive/           # Inactive items
├── MOCs/              # Navigation hubs
├── Days/              # Daily notes (YYYYMMDD format)
├── Meetings/          # Meeting notes
├── Inbox/             # Quick captures for processing
├── People/            # Stakeholder & relationship notes
├── Templates/         # Note templates
└── .obsidian/         # Obsidian configuration
```

---

## Essential Files

### Navigation Hub
**INDEX.md** - Central navigation with:
- Quick links to common tasks
- Folder descriptions
- Workflow reminders
- Hotkey reference
- Troubleshooting

### Command Center
**Dashboard.md** - Daily operational hub with:
- Today's action items (Dataview query)
- Recent activity
- Active projects
- Quick links to key areas
- Inbox status

### Action Tracking
**Todos.md** - Centralized task management:
- Active action items (table format)
- Categorized by urgency/importance
- Links to source notes
- Owner & due date tracking

### Onboarding
**START HERE.md** - Phased onboarding:
- Phase 1: First-time setup (15 min)
- Phase 2: Daily operations (core workflow)
- Phase 3: Power user features (optional)

---

## Template System

### Daily Note Template
```yaml
---
date: {{date:YYYY-MM-DD}}
day_of_week: {{date:dddd}}
tags: ["#daily"]
---

# {{date:YYYY-MM-DD}} - {{date:dddd}}

## 🎯 Today's Focus
- [ ] Priority 1
- [ ] Priority 2
- [ ] Priority 3

## 📅 Meetings
<!-- Quick meeting notes -->

## 📝 Notes
<!-- Capture throughout the day -->

## ✅ Completed
- [x] Completed items

## 💡 Insights & Learnings
<!-- Extract to Areas/ -->

## Tomorrow's Priorities
- [ ] Carry forward or new priority
```

### Meeting Notes Template
```yaml
---
date: {{date:YYYY-MM-DD}}
tags: ["#meeting"]
attendees: []
related_areas: []
---

# {{date:YYYYMMDD}} - Meeting Title

**Date:** {{date:YYYY-MM-DD}}
**Attendees:**
**Related:**

## Agenda
-

## Discussion Notes
-

## Decisions Made
-

## Action Items
| Action | Owner | Due | Status |
|--------|-------|-----|--------|
|        |       |     | [ ]    |

## Follow-up
-
```

### Area Note Template
```yaml
---
tags: ["#area"]
updated: {{date:YYYY-MM-DD}}
---

# Area Name

## Purpose
What this area covers and why it matters

## Current Status
High-level overview of where things stand

## Key Insights
- {{date:YYYY-MM-DD}}: Insight from [[Source Note]]
- Pattern or learning observed

## Active Initiatives
- [[Project/Initiative 1]]
- [[Project/Initiative 2]]

## Resources
- [[Resource 1]]
- [[Resource 2]]

## Related
- [[Related Area]]
- [[MOC/Relevant MOC]]
```

### MOC Template
```yaml
---
tags: ["#moc"]
updated: {{date:YYYY-MM-DD}}
---

# MOC Name

## Overview
Purpose of this map and what it connects

## Key Concepts
### Concept Category 1
- [[Note 1]]
- [[Note 2]]

### Concept Category 2
- [[Note 3]]
- [[Note 4]]

## Projects
- [[Active Project 1]]
- [[Active Project 2]]

## Areas
- [[Related Area 1]]
- [[Related Area 2]]

## Resources
- [[Resource 1]]
- [[Resource 2]]

## Recent Activity
<!-- Dataview query or manual links -->
```

---

## Workflow Patterns

### Daily Workflow
**Morning (5 min)**
1. `Cmd + 0` → Open today's note
2. Review yesterday's "Tomorrow's Priorities"
3. Set today's 3 priorities
4. Check Dashboard for action items

**During Day**
- Capture notes in today's note
- Create full meeting notes for important meetings
- Add actions to Todos.md
- Quick captures to Inbox/

**Evening (10 min)**
1. Mark completed items
2. Extract action items to Todos.md
3. Link insights to Areas/
4. Set tomorrow's priorities

### Weekly Review (30 min)
1. Review all daily notes (Mon-Fri)
2. Extract patterns → Areas/
3. Update MOCs/ with strategic insights
4. Clean Todos.md
5. Process Inbox/ (goal: empty)
6. Plan next week

### Information Processing
**Decision Tree:**
```
New Information
    ├─ Time-bound with deadline? → Projects/
    ├─ Ongoing responsibility? → Areas/
    ├─ Reference material? → Resources/
    ├─ Connects multiple areas? → MOCs/
    ├─ Unsure? → Inbox/ (process within 48h)
    └─ Completed? → Archive/
```

---

## Obsidian Configuration

### Required Core Plugins
1. **Daily Notes**
   - Location: `Days/`
   - Format: `YYYYMMDD`
   - Template: `Templates/Daily Note.md`

2. **Templates**
   - Folder: `Templates/`

### Essential Hotkeys
| Command | Hotkey | Purpose |
|---------|--------|---------|
| Open today's note | `Cmd + 0` | Start each day |
| Quick switcher | `Cmd + O` | Find any note |
| Insert template | `Cmd + Alt + T` | Apply templates |
| Graph view | `Cmd + G` | Visualize connections |
| Command palette | `Cmd + P` | Access all commands |

### Recommended Community Plugins
1. **Dataview** - Query notes like database
2. **QuickAdd** - One-hotkey captures
3. **Calendar** - Visual daily note navigation
4. **Tag Wrangler** - Tag management

---

## Tagging Strategy

### Hierarchical Tags
```
#daily              # Daily notes
#meeting            # Meeting notes
#area               # Area notes
#project            # Project notes
#moc                # Maps of Content
#resource           # Reference materials

#insight            # Key learnings
#decision           # Decisions made
#question           # Open questions
#action             # Action items
#blocker            # Blockers to progress
```

### Tag Usage
- Use sparingly (3-5 tags per note max)
- Prefer links over tags for relationships
- Tags for querying, links for navigation

---

## Link Strategy

### Bidirectional Linking
- Link from daily notes → Areas/Projects
- Link from Areas → daily notes (with dates)
- Link between related concepts
- Link decisions to their context

### Link Patterns
```markdown
<!-- In daily note -->
Key insight about [[Areas/Domain Knowledge]]

<!-- In Area note -->
- 2025-01-15: Discovery from [[Days/20250115]]
- Pattern observed in [[Projects/Active Project]]

<!-- In MOC -->
Related concepts: [[Concept A]] and [[Concept B]]
```

---

## Setup Sequence for Claude

### Step 1: Create Folder Structure
```bash
mkdir -p {Projects,Areas,Resources,Archive,MOCs,Days,Meetings,Inbox,People,Templates,.obsidian}
```

### Step 2: Create Core Files
1. INDEX.md (navigation hub)
2. Dashboard.md (command center)
3. Todos.md (action tracking)
4. START HERE.md (onboarding)
5. README.md (vault purpose)

### Step 3: Create Templates
1. Daily Note.md
2. Meeting Notes.md
3. Area Note.md
4. MOC Template.md
5. Project Brief.md
6. Weekly Review.md

### Step 4: Create Example Content
1. Example Area note
2. Example MOC
3. Example daily note
4. Example meeting note
5. Sample Todos.md entry

### Step 5: Create Documentation
1. Workflows.md (all workflows)
2. PARA Explanation.md (methodology)
3. MOC Guide.md (how to use MOCs)
4. Quick Reference.md (common tasks)

### Step 6: Obsidian Configuration
1. Settings guide for plugins
2. Hotkey recommendations
3. Appearance suggestions

---

## Adaptation Guidelines

### For Different Use Cases

**Professional/Work**
- Areas: Projects, Strategy, Team, Learning
- MOCs: Domain-specific (Product, Engineering, etc.)
- Focus: Meeting notes, project tracking

**Academic/Research**
- Areas: Courses, Research Topics, Teaching
- MOCs: Subject-specific concept maps
- Focus: Literature notes, research synthesis

**Personal/Life**
- Areas: Health, Finance, Relationships, Hobbies
- MOCs: Life domains
- Focus: Goals, reflections, planning

**Creative/Writing**
- Areas: Projects, Ideas, Research, Publishing
- MOCs: Theme-based, character-based
- Focus: Idea capture, draft management

### Customization Points
1. **Folder names**: Adjust to domain (e.g., "Courses" instead of "Projects")
2. **Templates**: Add fields relevant to use case
3. **Tags**: Create domain-specific taxonomy
4. **MOCs**: Structure around your mental models
5. **Areas**: Match your actual responsibilities

---

## Success Metrics

### Week 1
- Daily notes created regularly (5/7 days)
- Basic capture workflow functional
- Action items tracked in Todos.md

### Month 1
- Weekly reviews completed
- Insights extracted to Areas/
- Natural linking between notes
- System feels helpful, not burdensome

### Month 3
- MOCs actively maintained
- Clear information flow
- Quick retrieval of information
- System adapted to personal needs

---

## Common Pitfalls to Avoid

1. **Over-organization**: Don't create structure before you have content
2. **Tag proliferation**: Start simple, add as needed
3. **Template perfection**: Good enough > perfect
4. **Rigid structure**: PARA is guideline, not law
5. **Orphan notes**: Regular linking and review prevents isolation
6. **Inbox neglect**: Process within 24-48 hours
7. **Project vs Area confusion**: If no end date, it's an Area

---

## Key Principles

1. **Capture First, Organize Later**: Get it down, refine during review
2. **Link Generously**: Future you will thank present you
3. **Review Regularly**: Weekly reviews maintain system health
4. **Start Simple**: Add complexity only when needed
5. **Trust the System**: Don't duplicate across multiple tools
6. **Make it Searchable**: Good titles and tags enable discovery
7. **Connect Ideas**: The magic is in the links, not the folders

---

## Claude Implementation Prompt

When asked to "unzip" or create this vault:

1. Create folder structure
2. Generate all core files (INDEX, Dashboard, START HERE, Todos)
3. Create all templates with proper frontmatter
4. Generate 2-3 example notes per type
5. Create comprehensive methodology documentation
6. Include Quick Reference guide
7. Add README with vault purpose
8. Provide user with:
   - Next steps for customization
   - First daily note to create
   - Bookmark recommendations

**Tone**: Helpful, not prescriptive. Emphasize adaptation over adoption.

**Format**: Clean markdown, proper frontmatter, extensive links between files.

**Focus**: Make it immediately usable but obviously customizable.

---

*Version: 1.0*
*Last Updated: 2025-11-13*
*Compatible with: Obsidian v1.4+*
