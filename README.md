# Second Brain for Obsidian

A complete, ready-to-use Second Brain system for [Obsidian](https://obsidian.md), combining the PARA method with Maps of Content (MOC). Includes interactive setup via [Claude Code](https://claude.ai/code).

## What's Inside

- **Full Guide** - Comprehensive PARA+MOC vault with examples, templates, and documentation
- **QuickStart** - Minimal 10-minute setup for getting started fast
- **Claude Code Integration** - Interactive setup and maintenance commands

## Quick Install

### Option 1: Clone and Open in Obsidian

```bash
git clone https://github.com/YOUR_USERNAME/second-brain-obsidian.git
cd second-brain-obsidian
```

Then open this folder as a vault in Obsidian.

### Option 2: Download ZIP

1. Click the green "Code" button above
2. Select "Download ZIP"
3. Extract and open in Obsidian

---

## Interactive Setup with Claude Code

The easiest way to get started is with Claude Code's interactive setup. This guides you through a personalized configuration based on your specific needs.

### Install Claude Code

If you haven't already, install Claude Code:

```bash
npm install -g @anthropic-ai/claude-code
```

### Run Interactive Setup

Navigate to where you want your vault and run:

```bash
claude
```

Then paste this prompt:

---

### Prompt to Install Second Brain

Copy and paste this entire prompt into Claude Code:

```
I want to set up a Second Brain system using the PARA+MOC methodology. Please help me create a personalized knowledge management vault.

Here's what I need you to do:

1. **Ask me about my use case** - Am I using this for work, personal life, academic research, creative projects, or a mix?

2. **Understand my pain points** - What's my biggest challenge? (scattered notes, losing ideas, no central system, etc.)

3. **Identify my Areas** - Help me figure out my 3-5 main ongoing responsibilities (work, health, learning, side projects, etc.)

4. **Create my vault structure:**
   - Create folders: Projects/, Areas/, Resources/, Archive/, MOCs/, Days/, Meetings/, Inbox/, Templates/
   - Create my personalized Area notes based on what I told you
   - Create Todos.md, Dashboard.md, and INDEX.md customized to my use case
   - Create essential templates (Daily Note, Meeting Notes, Weekly Review)

5. **Walk me through my first daily note:**
   - Create today's note in Days/YYYYMMDD.md
   - Help me set my first 3 priorities
   - Capture one thought or idea I have right now

6. **Teach me the core workflow:**
   - Morning: Open daily note, set priorities
   - During day: Capture in daily note
   - Evening: Review, extract insights to Areas
   - Weekly: Process inbox, update Areas, plan ahead

7. **Show me the key commands:**
   - How to find any note
   - How to create links between notes
   - How to use templates

Keep it conversational and adapt to my responses. Don't overwhelm me - we can always add more later. The goal is to get me capturing and organizing TODAY.

Let's start! Ask me about my primary use case.
```

---

## Available Claude Code Commands

Once you have the vault set up, you can use these slash commands in Claude Code:

### `/setup-brain`
Interactive first-time setup. Creates a personalized vault based on your needs.

### `/brain-check`
Health diagnostic for your vault. Analyzes your usage and provides actionable fixes.

### `/brain-tour`
Guided tour of your vault using your actual notes as examples.

---

## Choose Your Path

### Path 1: Full Guide (Learn the methodology)
1. Open this folder in Obsidian
2. Read `START HERE.md`
3. Follow Phase 1 setup (15 minutes)
4. Explore the examples and documentation

Best for: People who want deep understanding before starting.

### Path 2: QuickStart (Start immediately)
1. Open `QuickStart/` folder in Obsidian
2. Read `START.md` (10 minutes)
3. Configure Obsidian settings
4. Press `Cmd + 0` and start using

Best for: Action-oriented people who learn by doing.

### Path 3: Claude Code Setup (Guided experience)
1. Run Claude Code in your vault folder
2. Use the prompt above or `/setup-brain`
3. Answer the questions
4. Start with a customized system

Best for: People who want personalized guidance.

---

## The System in 30 Seconds

**PARA Method** organizes everything by actionability:
- **Projects** - Has a deadline
- **Areas** - Ongoing forever (work, health, learning)
- **Resources** - Reference for later
- **Archive** - Done/inactive

**Daily Notes** are the heart:
- Morning: Set 3 priorities
- During day: Capture everything
- Evening: Review & plan tomorrow

**Weekly Review** keeps it healthy:
- Process inbox
- Extract insights to Areas
- Plan next week

---

## What's Included

```
second-brain-obsidian/
├── README.md              # This file
├── VAULT_README.md        # Detailed vault documentation
├── START HERE.md          # Phased onboarding guide
├── INDEX.md               # Navigation hub
├── Dashboard.md           # Daily command center
├── Todos.md               # Task tracking
│
├── PARA Explained.md      # Core methodology
├── MOC Guide.md           # Navigation strategy
├── Workflows.md           # Daily/weekly routines
├── Quick Reference.md     # Common tasks
│
├── Projects/              # Time-bound work
├── Areas/                 # Ongoing responsibilities
├── Resources/             # Reference materials
├── Archive/               # Completed items
├── MOCs/                  # Navigation hubs
├── Days/                  # Daily notes (examples)
├── Meetings/              # Meeting notes
├── Inbox/                 # Quick captures
├── Templates/             # Note templates
│
├── QuickStart/            # Minimal 10-min setup
│   ├── START.md
│   └── Templates/
│
└── .claude/commands/      # Claude Code integration
    ├── setup-brain.md
    ├── brain-check.md
    └── brain-tour.md
```

---

## Requirements

- **Obsidian** v1.4+ (free at [obsidian.md](https://obsidian.md))
- **Claude Code** (optional, for interactive setup)

### Recommended Obsidian Plugins
- **Daily Notes** (core) - For daily note workflow
- **Templates** (core) - For note templates
- **Dataview** (community) - For Dashboard queries
- **Calendar** (community) - Visual daily note navigation

---

## Credits

This system synthesizes ideas from:
- **Tiago Forte** - PARA method (Building a Second Brain)
- **Nick Milo** - Maps of Content (Linking Your Thinking)
- **Andy Matuschak** - Evergreen notes principles

---

## License

MIT License. Use it, adapt it, share it.

If this helped you, pay it forward by helping someone else build their second brain.

---

## Getting Help

- Open an issue on this repo
- Check `Quick Reference.md` for common tasks
- Run `/brain-check` in Claude Code for diagnostics
- Read `VAULT_README.md` for detailed documentation

---

**Ready to start?** Clone the repo, open in Obsidian, and read `START HERE.md`.

Or fire up Claude Code and paste the setup prompt above for a guided experience.
