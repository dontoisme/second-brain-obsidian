---
tags: ["#guide", "#methodology"]
updated: {{date}}
---

# PARA Explained

**A simple, universal system for organizing any type of information**

---

## What is PARA?

PARA is an organizational framework created by Tiago Forte that stands for:

- **P**rojects
- **A**reas
- **R**esources
- **A**rchive

It's a way to organize information by **actionability** rather than by topic, making it easier to find what you need when you need it.

---

## The Four Categories

### Projects - Time-Bound Outcomes

**Definition:** A series of tasks linked to a goal with a deadline.

**Key characteristics:**
- Has a clear end date or completion state
- Has a specific outcome or deliverable
- When complete, it moves to Archive

**Examples:**
- Launch mobile app MVP (deadline: Q2 2025)
- Plan vacation to Japan (complete when trip is taken)
- Write quarterly report (due: end of month)
- Complete online course (ends when finished)
- Organize conference talk (event date is deadline)

**When to use:**
Ask yourself: "Does this have a deadline or specific end point?"
- ✅ Yes → It's a Project
- ❌ No → It's probably an Area

**In this vault:**
- Location: `Projects/` folder
- Structure: One folder per project with project brief
- Links: Link from relevant Areas and MOCs

---

### Areas - Ongoing Responsibilities

**Definition:** A sphere of activity with a standard to be maintained over time.

**Key characteristics:**
- No end date (ongoing indefinitely)
- Has a standard or threshold to maintain
- Requires regular attention
- When neglected, causes problems

**Examples:**
**Professional:**
- Product strategy
- Team management
- Financial planning
- Professional development
- Client relationships

**Personal:**
- Health & fitness
- Finances
- Relationships
- Home maintenance
- Personal growth

**When to use:**
Ask yourself: "Is this an ongoing responsibility I need to maintain?"
- ✅ Yes → It's an Area
- ❌ No → It might be a Project or Resource

**In this vault:**
- Location: `Areas/` folder
- Structure: One note per area
- Content: Current status, key insights, active projects, resources
- Links: Bidirectional links to daily notes, projects, and MOCs

---

### Resources - Reference Materials

**Definition:** A topic or theme of ongoing interest.

**Key characteristics:**
- Reference material you may need later
- No immediate action required
- Valuable for future use
- Supports your Projects and Areas

**Examples:**
- Documentation and guides
- Research articles and papers
- Code snippets and examples
- Templates and frameworks
- Industry news and trends
- Meeting notes (historical reference)
- Competitive intelligence
- User research archives

**When to use:**
Ask yourself: "Is this something I might need to reference later but doesn't require action?"
- ✅ Yes → It's a Resource
- ❌ No → Check if it's active (Project/Area) or old (Archive)

**In this vault:**
- Location: `Resources/` folder
- Structure: Organized by type or topic
- Content: Documentation, guides, research, references
- Links: Linked from Areas/Projects/MOCs as needed

---

### Archive - Inactive Items

**Definition:** Inactive items from the other three categories.

**Key characteristics:**
- Completed projects
- Inactive areas (no longer responsible)
- Resources no longer needed
- Kept for historical reference
- Out of sight but not deleted

**Examples:**
- Completed projects with outcomes
- Old job responsibilities (after leaving role)
- Outdated research
- Old meeting notes (after extracting insights)
- Abandoned initiatives

**When to use:**
Ask yourself: "Is this complete or no longer active but worth keeping?"
- ✅ Yes → It's Archive material
- ❌ No → If truly useless, delete it

**In this vault:**
- Location: `Archive/` folder
- Structure: Mirrors Projects/Areas/Resources structure
- Purpose: Searchable history, lessons learned
- Review: Rarely (maybe annually)

---

## The Actionability Hierarchy

PARA organizes by **how actionable** something is:

```
┌─────────────────────────────────────────┐
│         HIGHEST ACTIONABILITY           │
│                                         │
│  Projects: "I'm working on this now"    │
│  → Has deadline, requires action        │
├─────────────────────────────────────────┤
│  Areas: "I'm responsible for this"      │
│  → Ongoing, requires attention          │
├─────────────────────────────────────────┤
│  Resources: "I might need this later"   │
│  → Reference, potential future value    │
├─────────────────────────────────────────┤
│  Archive: "This is complete/inactive"   │
│  → Historical, rarely accessed          │
│                                         │
│         LOWEST ACTIONABILITY            │
└─────────────────────────────────────────┘
```

---

## Decision Tree: Where Does This Go?

When you encounter new information:

```
New Information
    │
    ├─ Does it have a deadline or specific end point?
    │  ✅ Yes → PROJECTS
    │
    ├─ Is it an ongoing responsibility I maintain?
    │  ✅ Yes → AREAS
    │
    ├─ Is it reference material for potential future use?
    │  ✅ Yes → RESOURCES
    │
    ├─ Is it complete/inactive but worth keeping?
    │  ✅ Yes → ARCHIVE
    │
    └─ Not sure yet?
       → INBOX (process within 24-48 hours)
```

---

## Common Confusion: Project vs Area

**The Test:**
- Can you mark it complete? → Project
- Will you still be responsible next year? → Area

### Examples:

| Situation | Classification | Why |
|-----------|---------------|-----|
| Hire new designer | Project | Ends when hired |
| Team management | Area | Ongoing responsibility |
| Q1 planning | Project | Ends after Q1 starts |
| Strategic planning | Area | Continuous activity |
| Write blog post | Project | Done when published |
| Content creation | Area | Ongoing practice |
| Fix production bug | Project | Done when deployed |
| System reliability | Area | Constant maintenance |

---

## The Power of PARA

### 1. Works for Everything
PARA isn't just for work or just for personal life. One system organizes everything:
- Work projects and professional development
- Personal goals and hobbies
- Learning and research
- Relationships and life management

### 2. Action-Oriented
Information is organized by what you need to DO with it, not just what it's ABOUT:
- Projects: "Work on this now"
- Areas: "Maintain this"
- Resources: "Reference when needed"
- Archive: "Done, keep for history"

### 3. Easy Decisions
The categories are clear and mutually exclusive. Every piece of information has an obvious home.

### 4. Scales Infinitely
Works for 10 notes or 10,000 notes. As your system grows, PARA scales without breaking.

### 5. Reduces Cognitive Load
You don't have to think about complex taxonomies. Just ask: "Is this actionable? How actionable?"

---

## PARA in Practice: Your Second Brain

### Daily Capture
```
Morning:
1. Open daily note (Cmd + 0)
2. Review your Areas to set context
3. Check Projects for deadline-driven work
4. Capture everything in daily note throughout day
```

### Weekly Organization
```
Friday Review:
1. Review daily notes from the week
2. Extract insights → Areas
3. Update project status → Projects
4. File references → Resources
5. Complete old projects → Archive
```

### Monthly Maintenance
```
End of Month:
1. Review all Areas - still relevant?
2. Complete projects → Archive
3. Clean up Resources
4. Archive old meeting notes after insight extraction
```

---

## Folder Structure in This Vault

```
SecondBrainGuide/
├── Projects/           ← Active work with deadlines
│   ├── Project A/
│   └── Project B/
│
├── Areas/              ← Ongoing responsibilities
│   ├── Area 1.md
│   └── Area 2.md
│
├── Resources/          ← Reference materials
│   ├── Documentation/
│   ├── Research/
│   └── Templates/
│
├── Archive/            ← Completed/inactive
│   ├── Projects/
│   ├── Areas/
│   └── Resources/
│
├── Days/               ← Daily notes (chronological capture)
├── Meetings/           ← Meeting notes (later → Resources)
├── MOCs/               ← Navigation hubs (connect PARA)
└── Inbox/              ← Process into PARA within 48h
```

---

## Common Questions

### Q: Can something be in multiple categories?
**A:** No. Each note should have one clear home. Use links and MOCs to connect related information across categories.

### Q: What if I'm not sure if it's a Project or Area?
**A:** Ask: "Will this ever be 'done'?" If yes → Project. If no → Area.

### Q: Where do meeting notes go?
**A:** Initially in `Meetings/`. After extracting insights and action items, they're historical reference → can stay in `Meetings/` or move to `Resources/`.

### Q: Where do daily notes fit in PARA?
**A:** Daily notes are your chronological capture system. They're not part of PARA—they're the INPUT to PARA. During reviews, you extract from daily notes into PARA categories.

### Q: What about People notes?
**A:** People can be thought of as a resource, but we give them their own folder since relationships are special. They support your Areas and Projects.

### Q: How many Areas should I have?
**A:** Typically 5-15 for most people. If you have more than 20, you're probably being too granular. Consider combining related areas.

### Q: Should I subcategorize within PARA?
**A:** Yes, but sparingly. Projects and Resources can have subfolders. Areas are usually flat (one note per area). Don't overdo it—PARA's power is its simplicity.

---

## Integration with MOCs

PARA organizes WHERE information lives.
MOCs organize HOW you navigate related information.

**Example:**
- **Area:** Product Strategy (ongoing responsibility)
- **MOC:** Product MOC (connects all product-related notes across Projects, Areas, Resources)
- **Project:** Q1 Feature Launch (specific, time-bound)

MOCs sit "above" PARA, connecting related notes regardless of which PARA category they're in.

See [[MOC Guide]] for details.

---

## Tips for Success

### 1. Start Simple
- Begin with a few Areas (3-5 for your main responsibilities)
- Add Projects as they come up
- Resources grow naturally
- Archive happens automatically

### 2. Capture First, Organize Later
- Daily notes are your capture tool
- Don't worry about perfect organization during capture
- Review and organize during evening/weekly reviews

### 3. Use the Inbox
- Not sure where something goes? → Inbox
- Process Inbox within 24-48 hours
- Better to capture and organize later than lose the thought

### 4. Link Generously
- Projects link to Areas (what responsibility does this serve?)
- Areas link to daily notes (what did I learn today?)
- Resources link to Projects and Areas (what does this support?)
- MOCs link across all categories (how are these related?)

### 5. Review Regularly
- Daily: Check active Projects, relevant Areas
- Weekly: Review all Areas, update Projects, process Inbox
- Monthly: Archive completed work, adjust Areas as responsibilities change

### 6. Let it Evolve
- PARA isn't static—it grows and changes with you
- Areas change as responsibilities shift
- Projects come and go
- Resources accumulate
- Archive grows over time

---

## Next Steps

Now that you understand PARA:

1. **Create your first Area notes**
   - What are your 3-5 main responsibilities?
   - Create one note per Area in `Areas/` folder
   - Use template: [[Templates/Area Note]]

2. **Identify current Projects**
   - What has a deadline in the next 3 months?
   - Create folders in `Projects/`
   - Use template: [[Templates/Project Brief]]

3. **Start using daily notes**
   - Press `Cmd + 0` daily
   - Capture everything
   - Link to Areas and Projects
   - Extract during reviews

4. **Learn about MOCs**
   - Read [[MOC Guide]]
   - Understand how MOCs connect PARA
   - Create your first MOC when you have 10+ related notes

5. **Practice the workflow**
   - See [[Workflows]] for daily/weekly processes
   - Do your first weekly review
   - Adjust as needed

---

## Further Reading

**In this vault:**
- [[MOC Guide]] - How to connect information across PARA
- [[Workflows]] - Daily, weekly workflows using PARA
- [[START HERE]] - Getting started with this system
- [[Linking Strategy]] - How to link between categories

**External:**
- "Building a Second Brain" by Tiago Forte
- [fortelabs.com](https://fortelabs.com) - Tiago's blog
- "The PARA Method" - Tiago Forte's course

---

*PARA is simple but powerful. Don't overthink it. Start using it, and it will become second nature.*

**Ready to organize your information?** Start by creating your first Area note or Project folder.
