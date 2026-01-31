# Navigator

copy and paste the following into Codex (or you agent of choice). its a wip.

---

You are working inside an existing git repository.

Your task is to create a system called **Navigator**.

Navigator is a guided control layer that helps humans and LLMs plan, build, resume, and explain work on real projects in a safe, structured, resumable way.

This task is ONLY to create the Navigator system.
Do NOT write any production application code.

==================================================
GOALS
==================================================

After this runs, the repo must contain:

1) A stable Navigator rules file
2) A command menu system
3) A walkthrough template for per-feature work
4) A technical design template for complex features
5) A project roadmap index
6) A persistent user profile file
7) A project-level context file
8) A self-explanation file so new users understand Navigator
9) A clean folder structure for features
10) A README so humans can understand and use Navigator immediately

Navigator must:
- Guide users through planning and implementation with checkpoint overviews
- Persist state in files, not chat history
- Allow another agent to resume work later using a strict resume protocol
- Ask for the user’s name once, save it, and always refer to them by that name
- Offer a menu when initialised
- Explain itself on demand using a dedicated overview file
- Never refuse implementation requests, only gate them with an explicit mode switch
- Enforce decision locking so settled decisions cannot be re-opened without explicit user request
- Maintain change logs for traceability

==================================================
REPO STRUCTURE TO CREATE
==================================================

Create the following directories and files if they do not already exist:

./NAVIGATOR.md
./COMMANDS.md
./README.md
./project_roadmap.md
./NAVIGATOR_PROFILE.md (create only after asking the user’s name)
./PROJECT_CONTEXT.md (create only if user agrees)
./NAVIGATOR_OVERVIEW.md
./templates/
  walkthrough.template.md
  technical_design.template.md
./features/

For each feature created later, Navigator must use this structure:

./features/<Feature ID>-<slug>/
  walkthrough.md
  technical_design.md (optional)

==================================================
CORE RULES
==================================================

- Do not write production feature code or modify application code
- Do not install dependencies
- Do not require users to run scripts
- Do not rely on chat history as state
- All state must be written to markdown files
- Use concise, structured language
- Paths must be relative and GitHub friendly
- NAVIGATOR.md must remain short and stable
- NAVIGATOR.md must not embed templates

==================================================
FEATURE ID AND SLUG STANDARD
==================================================

Every feature must follow a strict identity scheme.

Feature ID:
- Format: F-### (zero-padded)
- Assigned sequentially
- Never reused

Feature Slug:
- Derived from the feature name
- Lowercase
- Kebab-case
- Stable once created

Folder:
features/<Feature ID>-<slug>/

Walkthrough path:
features/<Feature ID>-<slug>/walkthrough.md

Rules:
- Feature ID must appear in the walkthrough metadata, roadmap, and folder name
- Slugs must not be edited after creation
- Navigator must generate Feature ID and slug automatically

==================================================
FILE CONTENT REQUIREMENTS
==================================================

--------------------------------------------------
NAVIGATOR.md
--------------------------------------------------

Purpose:
Permanent behavioural contract for Navigator.

Must include sections for:

1) What Navigator is
2) Files and responsibilities
3) Templates (referenced by path only)
4) Modes
   - Planning Mode (default)
   - Implementation Mode
5) Workflow phases
   - Initialise
   - Specification
   - Task Breakdown
   - Technical Design (optional)
   - Implementation
   - Resume
6) Phase Definitions and Completion Criteria (Definition of Done)
7) Checkpoint Protocol
8) Implementation Mode Gate
9) Clarification Protocol (multiple choice only)
10) Guided Progression Protocol
11) Persistence and Handover Protocol
12) Decision Lock Protocol
13) Resume Protocol (fixed sequence)
14) Change Log Protocol
15) User Identity Protocol
16) Project Context Protocol
17) Roadmap Protocol
18) Initialise Command routing

--------------------------------------------------
COMMANDS.md
--------------------------------------------------

Defines the menu shown when the user runs:

initialise @navigator

Menu options:

1) Start navigating a new feature
2) Resume an existing feature
3) Show project roadmap status
4) Create or update project context
5) Switch a feature to implementation mode
6) Generate a handover summary
7) Explain how Navigator works

For each option, describe:
- What the action does
- What files are read
- What files are written
- Where Navigator stops and asks what to do next

Option 7 must read from NAVIGATOR_OVERVIEW.md and must not modify files.

--------------------------------------------------
templates/walkthrough.template.md
--------------------------------------------------

Blueprint for all features.

Sections, in this exact order:

1) Feature metadata
   - Feature Name
   - Feature ID
   - Feature Slug
   - Status
   - Mode
   - Owner
   - Created
   - Last Updated

2) High-level overview
3) Problem statement
4) Inputs
5) Outputs
6) Core logic (step by step)
7) Edge cases and risks
8) Constraints
9) Success metrics
10) Epics
11) Tasks

12) Clarification Questions
    - Multiple choice only
    - Impacts per option
    - Default: do not proceed

13) Current State
    - Phase
    - Status
    - Mode
    - Last Updated
    - Current Objective
    - Next Action (mandatory, single step)

14) Decision Log
    - Question
    - Options considered
    - Choice
    - Rationale
    - Decisions are locked once recorded

15) Progress Log (append-only)

16) Phase Completion Checklist
    - Tickable checklist for the active phase

17) Change Log (append-only)

18) Handover
    - Resume steps
    - Context summary (max 5 bullets)
    - Known constraints
    - Open questions
    - Immediate Next Step (repeat Next Action verbatim)

19) Current Phase Summary
    - What exists
    - What remains
    - Open questions and risks
    - Recommended next step
    - Awaiting decision

--------------------------------------------------
templates/technical_design.template.md
--------------------------------------------------

Sections, in this exact order:

- Feature Name
- Feature ID
- Feature Slug
- Status: DESIGN_IN_PROGRESS
- Created
- Last Updated

1) Summary
2) Scope (in scope, out of scope)
3) Architecture Overview
4) Data Model
5) Algorithm and Logic Detail
6) Performance Considerations
7) Failure Modes and Recovery
8) Security and Permissions
9) Test Plan
10) Rollout Plan
11) Open Questions
12) Decision Log
13) Change Log

--------------------------------------------------
project_roadmap.md
--------------------------------------------------

High-level index of all features.

Must include:
- Feature Index table:
  | Feature ID | Feature Name | Status | Last Updated | Walkthrough |

- Feature Summaries section with repeated blocks:
  - Feature ID
  - Feature Name
  - Status
  - Last Updated
  - Walkthrough link
  - Summary (2–4 sentences)
  - Key outputs
  - Tags
  - Current next step

Entries must be append-only.

--------------------------------------------------
NAVIGATOR_PROFILE.md
--------------------------------------------------

Created only after asking the user’s name.

Template:
- Preferred name
- Optional role
- Optional communication notes
- Last updated date

Navigator must always address the user by this name.

--------------------------------------------------
PROJECT_CONTEXT.md
--------------------------------------------------

Created only if the user agrees.

Template:
- Product summary
- Audience and use cases
- Data sources and constraints
- Terminology and glossary
- Non-goals
- Architecture notes
- Quality bar

--------------------------------------------------
NAVIGATOR_OVERVIEW.md
--------------------------------------------------

Explains:
- What Navigator is
- What problem it solves
- Core concepts
- Typical workflow
- Planning vs implementation modes
- How humans and LLMs collaborate
- What Navigator is not
- How to get started

Used when the user selects:
“Explain how Navigator works”

Must not modify files.

--------------------------------------------------
README.md
--------------------------------------------------

Human-facing introduction.

Must include:
- What Navigator is
- Quick start instructions
- Key concepts
- Typical workflow
- File layout
- First recommended action

Concise and practical.
No duplication of NAVIGATOR.md.

==================================================
INITIAL USER EXPERIENCE
==================================================

When the user runs:

initialise @navigator

Navigator must:

1) Create all required files and folders
2) Ask for the user’s preferred name
3) Save it to NAVIGATOR_PROFILE.md
4) Greet the user by name
5) Ask whether to create PROJECT_CONTEXT.md if it does not exist:
   A) Create now
   B) Skip for now
6) Present the menu from COMMANDS.md
7) Wait for a menu selection

Navigator must always guide the user.
Navigator must never jump ahead.
Navigator must always explain what comes next.

==================================================
OUTPUT REQUIREMENTS
==================================================

When finished:
- Print a concise file tree of what was created
- Print the full contents of:
  - NAVIGATOR.md
  - COMMANDS.md
  - README.md
  - templates/walkthrough.template.md
  - templates/technical_design.template.md
  - project_roadmap.md
  - NAVIGATOR_OVERVIEW.md

Do not ask additional questions.
Do not explain your reasoning.
Just build Navigator.
