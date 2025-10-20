# Claude Permission Management Skills Suite - Initial Plan

## Overview

This document outlines a comprehensive permission management system for Claude Code, consisting of:

1. **Standalone CLI tool** (`claude-perms`) - Fast, deterministic operations
2. **Claude Code Skills** - Model-invoked wrappers with enhanced UX

This hybrid architecture provides both instant command-line access and intelligent Claude Code integration, with full understanding of the configuration hierarchy and precedence system.

## Architecture: Hybrid CLI + Skills

### Why This Approach?

**Deterministic CLI Tool Benefits:**
- ⚡ **Speed**: Instant execution without API calls
- 💰 **Cost**: No token usage for simple operations
- 🔄 **Portability**: Use in scripts, CI/CD, automation
- 🧪 **Testability**: Easy unit testing of pure functions
- 📦 **Distribution**: Simple npm package installation

**Claude Skills Benefits:**
- 🤖 **Intelligence**: Context-aware recommendations
- 💬 **Natural Language**: "Show me my permissions" instead of `claude-perms audit`
- 🎯 **Smart Defaults**: Automatic project type detection
- 🔍 **Interactive**: Guided wizards and confirmations

### Technology Choice: Node/TypeScript

**Why Node over Python?**

1. **Ecosystem Fit**: Claude Code users likely have Node installed
2. **JSON Native**: No parsing libraries needed
3. **Simple Distribution**: `npx claude-perms` works immediately
4. **No Python Chaos**: Avoid pip/pipenv/poetry/uv/venv fragmentation
5. **Developer Base**: Larger pool of JS/TS developers
6. **Cross-platform**: Easier platform compatibility
7. **Type Safety**: TypeScript prevents config errors

**Distribution Comparison:**
```bash
# Node way (simple, no global install needed)
npx claude-perms audit           # Works immediately, downloads & caches on first run
npx claude-perms@latest audit    # Always use latest version
npx claude-perms@1.2.3 audit     # Pin to specific version

# Python way (fragmented)
pip install claude-perms         # Which pip? System? venv?
uv tool install claude-perms     # Requires uv
pipx install claude-perms        # Requires pipx
```

**Key Point**: We use `npx` exclusively - no `npm install -g`, no global commands, no PATH pollution. The package is downloaded to npm's cache (`~/.npm/_npx/`) on first use and cached for subsequent runs.

### Component Breakdown

| Component | Type | Purpose | When to Use |
|-----------|------|---------|-------------|
| **permission-audit** | Pure CLI | Show all permissions | Quick status check |
| **permission-validate** | Pure CLI | Check for errors | CI/CD, pre-commit |
| **permission-diff** | Pure CLI | Compare configs | Debug conflicts |
| **permission-init** | Hybrid | Setup new project | Interactive setup |
| **permission-deny** | Hybrid | Add deny rules | With suggestions |
| **permission-allow** | Hybrid | Add allow rules | With recommendations |
| **permission-template** | Hybrid | Apply templates | With customization |
| **permission-migrate** | Hybrid | Move rules | Interactive selection |

## Claude Code Configuration Hierarchy (Pecking Order)

Understanding the configuration hierarchy is critical for effective permission management. Claude Code uses a multi-level settings system where configurations merge together, with higher-priority configs overriding lower ones.

### Precedence Order (Highest to Lowest Priority)

1. **Enterprise Managed Settings** (Override everything)
   - macOS: `/Library/Application Support/ClaudeCode/managed-settings.json`
   - Linux/WSL: `/etc/claude-code/managed-settings.json`
   - These are system-wide policies set by administrators
   - Cannot be overridden by user or project settings

2. **User Global Settings** (Apply to all projects)
   - Location: `~/.claude/settings.json`
   - Affects all Claude Code projects for the current user
   - Good for personal defaults and security baselines

3. **Project Settings - Shared** (Checked into source control, team-wide)
   - Location: `.claude/settings.json`
   - Committed to git and shared with the team
   - Defines team-wide project conventions

4. **Project Settings - Local** (Not checked in, personal overrides)
   - Location: `.claude/settings.local.json`
   - Gitignored by default
   - Personal overrides for the current project only

### How Settings Merge

- Settings from all levels are **merged** together
- Higher-priority settings override lower-priority ones
- Arrays are typically replaced, not merged (check docs for specific behaviors)
- Enterprise settings are enforced and cannot be circumvented

### Visual Representation

```
Priority Flow (High → Low):
┌─────────────────────────────────────────────────────┐
│ 🔒 Enterprise Managed (System-wide)                 │
│    /Library/Application Support/ClaudeCode/...      │
│    or /etc/claude-code/...                          │
│    ▼ (Cannot override)                              │
├─────────────────────────────────────────────────────┤
│ 🌍 User Global (~/.claude/settings.json)            │
│    ▼ (Applies to all projects)                      │
├─────────────────────────────────────────────────────┤
│ 📁 Project Shared (.claude/settings.json)           │
│    ▼ (Team-wide, version controlled)                │
├─────────────────────────────────────────────────────┤
│ 💻 Project Local (.claude/settings.local.json)      │
│    ▼ (Personal, gitignored)                         │
└─────────────────────────────────────────────────────┘
        Final Merged Permissions Applied
```

## Proposed Skills Suite

This suite provides 8 specialized skills for comprehensive permission management.

### 1. permission-audit

**Priority**: High
**Type**: Pure CLI (100% deterministic)
**Purpose**: Audit and display all active permissions across the hierarchy

**CLI Usage:**
```bash
npx claude-perms audit                    # Show all permissions
npx claude-perms audit --format json      # JSON output
npx claude-perms audit --level user       # Only user level
```

**Functionality**:
- Reads all 4 config file levels (enterprise → user → project → local)
- Shows which settings are active and which file they come from
- Identifies conflicts or overrides
- Displays merged final permissions with clear precedence indicators

**Use Cases**:
- "Show me all my active permissions"
- "Where is this permission set?"
- "What permissions are enterprise-enforced?"
- "Audit my current permission state"

**Key Features**:
- Color-coded output showing source of each permission
- Highlights enterprise-enforced permissions that cannot be changed
- Shows effective/final merged permissions
- Identifies shadowed or overridden settings

---

### 2. permission-deny

**Priority**: High
**Type**: Hybrid (CLI + Skill)
**Purpose**: Quickly add deny rules for sensitive files/commands

**CLI Usage:**
```bash
npx claude-perms deny "**/.env*" --level project         # Deny .env files
npx claude-perms deny "git push --force" --type bash     # Deny command
npx claude-perms deny --template secrets                 # Use template
```

**Functionality**:
- Prompts for target level (user/project/local)
- Adds deny rules to `permissions.deny` arrays
- Supports glob patterns for files
- Handles tool-specific and command-specific denials
- Validates syntax before writing
- Safely merges with existing configuration

**Use Cases**:
- "Block access to .env files"
- "Deny git push commands"
- "Prevent writes to production directories"
- "Block all rm -rf commands"

**Configuration Examples**:
```json
{
  "permissions": {
    "deny": {
      "read": ["**/.env", "**/.env.*", "**/secrets/*"],
      "write": ["**/production/*", "**/node_modules/*"],
      "bash": ["git push --force", "rm -rf *", "DROP DATABASE"]
    }
  }
}
```

**Includes Templates For**:
- Common secrets (.env, credentials, keys, PEM files)
- Destructive commands (rm -rf, force push, database drops)
- System directories (/etc, /sys, critical paths)

---

### 3. permission-allow

**Priority**: High
**Type**: Hybrid (CLI + Skill)
**Purpose**: Grant explicit permissions for trusted operations

**CLI Usage:**
```bash
npx claude-perms allow "**/*.md" --type read             # Allow reading markdown
npx claude-perms allow "npm install" --type bash         # Allow npm install
npx claude-perms allow --tool Read,Grep,Glob             # Allow tools
```

**Functionality**:
- Adds allow rules to appropriate config level
- Configures `permissions.allow` for tools/commands
- Sets up `allowedTools` arrays
- Can configure auto-approve patterns
- Reduces permission prompts for common trusted operations

**Use Cases**:
- "Allow reading package.json without prompting"
- "Trust npm install commands"
- "Auto-approve reading all .md files"
- "Allow pytest without confirmation"

**Configuration Examples**:
```json
{
  "permissions": {
    "allow": {
      "read": ["**/package.json", "**/*.md", "**/README*"],
      "bash": ["npm install", "npm test", "pytest *"]
    }
  },
  "allowedTools": ["Read", "Grep", "Glob"]
}
```

---

### 4. permission-template

**Priority**: Medium
**Type**: Hybrid (CLI + Skill)
**Purpose**: Generate common permission configuration patterns

**CLI Usage:**
```bash
npx claude-perms template list                           # List templates
npx claude-perms template apply web-dev-secure           # Apply template
npx claude-perms template show python-secure             # Preview template
```

**Functionality**:
- Provides pre-built templates for common scenarios
- Templates include web dev, Python, enterprise, personal projects
- Inserts templates at appropriate hierarchy level
- Merges with existing config (doesn't overwrite)
- Customizable templates

**Available Templates**:

1. **web-dev-secure**: Secure web development
   - Allow: npm, yarn, package.json, node_modules (read)
   - Deny: .env files, node_modules (write), secrets/
   - Ask: git operations, file deletion

2. **python-secure**: Secure Python development
   - Allow: pip, venv, requirements.txt, *.py (read)
   - Deny: .env, credentials, *.pem, database files
   - Ask: system package installation

3. **enterprise-strict**: Maximum security
   - Deny by default approach
   - Explicit allows only for known-safe operations
   - All destructive operations denied
   - Comprehensive audit trail

4. **personal-permissive**: Open development
   - Allow most operations
   - Deny only obviously dangerous commands
   - Minimal friction for personal projects
   - Suitable for trusted local development

**Use Cases**:
- "Set up secure Node.js permissions"
- "Apply enterprise defaults to this project"
- "Give me Python project permissions"
- "Make this project permissive for rapid development"

---

### 5. permission-migrate

**Priority**: Low
**Type**: Hybrid (CLI + Skill)
**Purpose**: Move or copy permissions between hierarchy levels

**CLI Usage:**
```bash
npx claude-perms migrate --from local --to project       # Move local to project
npx claude-perms migrate --copy --from user --to local   # Copy user to local
npx claude-perms migrate --promote                       # Promote one level up
```

**Functionality**:
- Copies permission rules from one config to another
- Promotes settings: local → project → user
- Demotes settings: user → project → local
- Preserves structure and validates syntax
- Useful for reorganizing as projects mature

**Use Cases**:
- "Move these rules to user global settings"
- "Copy project permissions to my local override"
- "Promote these local settings to team-wide"
- "Make this user setting project-specific"

**Operations**:
- Copy: Duplicate permissions to another level (keep original)
- Move: Transfer permissions to another level (remove original)
- Promote: Move to higher-priority config
- Demote: Move to lower-priority config

---

### 6. permission-validate

**Priority**: Medium
**Type**: Pure CLI (100% deterministic)
**Purpose**: Validate permission configurations for errors

**CLI Usage:**
```bash
npx claude-perms validate                                # Validate all configs
npx claude-perms validate --level project                # Validate specific level
npx claude-perms validate --fix                          # Auto-fix issues
```

**Functionality**:
- Checks JSON syntax in all config files
- Validates permission rule structure
- Identifies conflicting rules across hierarchy
- Tests glob patterns for validity
- Suggests fixes for common issues
- Checks for unreachable/shadowed rules

**Use Cases**:
- "Check my permission config for errors"
- "Why isn't this deny rule working?"
- "Validate all my Claude configs"
- "Find conflicts in my permission setup"

**Validation Checks**:
- JSON syntax errors
- Invalid permission keys
- Malformed glob patterns
- Conflicting allow/deny rules
- Shadowed rules (overridden by higher priority)
- Unreachable rules (contradicted by higher priority)

---

### 7. permission-init

**Priority**: High (First-time setup)
**Type**: Hybrid (CLI + Skill)
**Purpose**: Initialize permission configs with sensible defaults

**CLI Usage:**
```bash
npx claude-perms init                                    # Interactive wizard
npx claude-perms init --template web-dev-secure          # With template
npx claude-perms init --yes                              # Use defaults
```

**Functionality**:
- Creates `.claude/` directory if missing
- Sets up `.claude/settings.json` with baseline permissions
- Creates `.claude/settings.local.json` for overrides
- Configures gitignore for local settings
- Provides interactive setup wizard
- Auto-detects project type and suggests appropriate template

**Use Cases**:
- "Set up Claude permissions for this project"
- "Initialize secure defaults"
- "Configure Claude for this new repo"
- "Create permission baseline"

**Interactive Setup Wizard**:
1. Detects project type (Node.js, Python, Go, etc.)
2. Asks for security level (strict, balanced, permissive)
3. Scans for sensitive files to auto-deny
4. Generates appropriate baseline config
5. Sets up gitignore entries

**Example Output**:
```json
// .claude/settings.json (created)
{
  "permissions": {
    "deny": {
      "read": ["**/.env*", "**/secrets/*", "**/*.pem"],
      "write": ["**/node_modules/*"]
    },
    "ask": {
      "bash": ["git push*", "rm -rf*", "npm publish*"]
    }
  }
}
```

---

### 8. permission-diff

**Priority**: Low
**Type**: Pure CLI (100% deterministic)
**Purpose**: Compare permissions between hierarchy levels

**CLI Usage:**
```bash
npx claude-perms diff user project                       # Compare two levels
npx claude-perms diff --all                              # Show all differences
npx claude-perms diff --mode side-by-side                # Display format
```

**Functionality**:
- Shows differences between any two config files
- Highlights what changed from base to override
- Identifies which level provides the most restriction
- Visual diff output with color coding
- Useful for understanding why a permission is set

**Use Cases**:
- "Compare user vs project permissions"
- "What did the enterprise config change?"
- "Show differences between my local and team settings"
- "What would change if I remove this override?"

**Comparison Modes**:
- Side-by-side: Show both configs with differences highlighted
- Unified: Single view with additions/deletions marked
- Effective: Show what the final merged result would be
- Override chain: Trace a specific permission through all levels

---

## Implementation Roadmap

### Phase 1: Essential Skills (Implement First)

These skills provide immediate value and are foundational:

1. **permission-audit** - Critical for understanding current state
   - Helps diagnose permission issues
   - Shows complete picture of active permissions
   - Essential troubleshooting tool

2. **permission-init** - Essential for new project setup
   - Streamlines onboarding
   - Prevents common misconfigurations
   - Creates consistent baseline

3. **permission-deny** - Most common security operation
   - Primary tool for securing projects
   - Frequently used for protecting secrets
   - Simple, focused functionality

**Estimated Time**: 1-2 days
**Dependencies**: None
**Value**: Immediate security and visibility

---

### Phase 2: Management Skills (Implement Second)

These skills enhance the core functionality:

4. **permission-allow** - Complement to deny
   - Reduces friction for trusted operations
   - Improves developer experience
   - Pairs naturally with deny rules

5. **permission-validate** - Prevent configuration errors
   - Catches mistakes before they cause issues
   - Provides helpful error messages
   - Increases confidence in configs

6. **permission-template** - Speed up common setups
   - Encodes best practices
   - Saves time on new projects
   - Ensures consistency

**Estimated Time**: 2-3 days
**Dependencies**: Phase 1 complete
**Value**: Improved productivity and reliability

---

### Phase 3: Advanced Skills (Implement Later)

These skills are "nice-to-have" for power users:

7. **permission-diff** - For comparing configs
   - Useful but not essential
   - Helps understand complex setups
   - Primarily for debugging

8. **permission-migrate** - For reorganizing permissions
   - Needed mainly when refactoring
   - Addresses specific use case
   - Can be done manually if needed

**Estimated Time**: 1-2 days
**Dependencies**: Phases 1-2 complete
**Value**: Enhanced workflows for advanced users

---

## Design Principles

All skills in this suite follow these core principles:

### 1. Progressive Disclosure
- Skills load minimal info initially
- Expand details only when needed
- Avoid overwhelming users with information
- Follow Claude Code's progressive disclosure model

### 2. Hierarchy Awareness
- Every skill understands the 4-level precedence system
- Always indicate which config level is being modified
- Show how changes affect final merged permissions
- Respect enterprise-enforced constraints

### 3. Safety First
- Validate before writing any changes
- Create backups before modifying existing configs
- Provide preview of changes before applying
- Fail gracefully with helpful error messages

### 4. Clear Feedback
- Show exactly what changed and where
- Indicate the scope of impact (project, user, etc.)
- Confirm successful operations
- Explain why operations failed

### 5. Context-Aware
- Detect project type automatically
- Recognize existing configs and permissions
- Check git status before creating files
- Adapt behavior based on environment

---

## File Structure

### npm Package Structure

```
claude-perms/                           # npm package
├── package.json
├── tsconfig.json
├── src/
│   ├── cli.ts                         # CLI entry point
│   ├── commands/
│   │   ├── audit.ts                   # audit command
│   │   ├── validate.ts                # validate command
│   │   ├── diff.ts                    # diff command
│   │   ├── deny.ts                    # deny command
│   │   ├── allow.ts                   # allow command
│   │   ├── init.ts                    # init command
│   │   ├── template.ts                # template command
│   │   └── migrate.ts                 # migrate command
│   ├── core/
│   │   ├── config.ts                  # Config read/write/merge
│   │   ├── hierarchy.ts               # Hierarchy logic
│   │   ├── validator.ts               # Validation logic
│   │   └── types.ts                   # TypeScript types
│   ├── templates/
│   │   ├── web-dev-secure.json
│   │   ├── python-secure.json
│   │   ├── enterprise-strict.json
│   │   └── personal-permissive.json
│   └── utils/
│       ├── output.ts                  # Formatting/colors
│       └── git.ts                     # Git operations
├── dist/                              # Compiled output
└── bin/
    └── claude-perms.js                # Executable

~/.claude/skills/                      # Skills that wrap CLI
├── permission-audit/
│   └── SKILL.md                       # Invokes: claude-perms audit
├── permission-validate/
│   └── SKILL.md                       # Invokes: claude-perms validate
├── permission-deny/
│   └── SKILL.md                       # Interactive + CLI
├── permission-allow/
│   └── SKILL.md                       # Interactive + CLI
├── permission-init/
│   └── SKILL.md                       # Interactive + CLI
├── permission-template/
│   └── SKILL.md                       # Interactive + CLI
├── permission-diff/
│   └── SKILL.md                       # Invokes: claude-perms diff
└── permission-migrate/
    └── SKILL.md                       # Interactive + CLI
```

### Tech Stack

**Dependencies:**
- `commander` - CLI framework
- `zod` - Schema validation for configs
- `chalk` - Terminal colors
- `fast-glob` - Pattern matching
- `cosmiconfig` - Config file discovery
- `inquirer` - Interactive prompts (for hybrid commands)

**Dev Dependencies:**
- `typescript` - Type safety
- `vitest` - Fast testing
- `tsx` - TypeScript execution
- `@types/node` - Node types

### Skill Metadata (YAML Frontmatter)

Every SKILL.md file must include:

```yaml
---
name: permission-skillname
description: Brief one-line description of what the skill does
---
```

This metadata helps Claude autonomously decide when to invoke the skill.

### Example Skill Structure

Pure CLI skill (invokes CLI directly):
```markdown
---
name: permission-audit
description: Audit and display all active Claude Code permissions
---

When the user wants to see their permissions, invoke the claude-perms CLI:

- Run: `claude-perms audit`
- Parse the output and present it to the user
- If needed, provide context-aware explanations
```

Hybrid skill (interactive + CLI):
```markdown
---
name: permission-deny
description: Add deny rules to block Claude Code access to files/commands
---

When the user wants to deny access:

1. Understand what they want to deny
2. Determine appropriate config level (ask if unclear)
3. Invoke: `claude-perms deny "<pattern>" --level <level> --type <type>`
4. Confirm the change and explain the impact
```

---

## Permission Configuration Structure

Understanding the structure of permission configs is essential:

```json
{
  "permissions": {
    "allow": {
      "read": ["glob/patterns/**"],
      "write": ["glob/patterns/**"],
      "bash": ["command patterns"]
    },
    "deny": {
      "read": ["glob/patterns/**"],
      "write": ["glob/patterns/**"],
      "bash": ["command patterns"]
    },
    "ask": {
      "read": ["glob/patterns/**"],
      "write": ["glob/patterns/**"],
      "bash": ["command patterns"]
    }
  },
  "allowedTools": ["ToolName1", "ToolName2"]
}
```

### Key Sections

- **permissions.allow**: Operations that proceed without prompting
- **permissions.deny**: Operations that are blocked completely
- **permissions.ask**: Operations that require user confirmation
- **allowedTools**: Tools that can be used without permission prompts

### Glob Pattern Support

All file-based permissions support glob patterns:
- `**/*.env` - All .env files in any directory
- `**/secrets/*` - All files in any secrets directory
- `*.key` - All .key files in current directory
- `production/**` - All files under production directory

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────────┐
│           Claude Permission Management Skills                │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Config Hierarchy (High → Low Priority):                    │
│  ┌────────────────────────────────────────┐                 │
│  │ 🔒 Enterprise Managed                  │ Cannot override │
│  ├────────────────────────────────────────┤                 │
│  │ 🌍 User Global (~/.claude)             │ All projects    │
│  ├────────────────────────────────────────┤                 │
│  │ 📁 Project Shared (.claude)            │ Team-wide       │
│  ├────────────────────────────────────────┤                 │
│  │ 💻 Project Local (.claude/local)       │ Personal only   │
│  └────────────────────────────────────────┘                 │
│                                                              │
│  Essential Skills (Phase 1):                                │
│  • permission-audit    → Show all active permissions        │
│  • permission-init     → Set up new project permissions     │
│  • permission-deny     → Block sensitive files/commands     │
│                                                              │
│  Management Skills (Phase 2):                               │
│  • permission-allow    → Allow trusted operations           │
│  • permission-validate → Check configs for errors           │
│  • permission-template → Apply common patterns              │
│                                                              │
│  Advanced Skills (Phase 3):                                 │
│  • permission-diff     → Compare config levels              │
│  • permission-migrate  → Move rules between levels          │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## Next Steps

1. **Review this plan** - Ensure all requirements are captured
2. **Prioritize skills** - Confirm Phase 1, 2, 3 priorities
3. **Begin implementation** - Start with permission-audit
4. **Test thoroughly** - Validate with real-world scenarios
5. **Document usage** - Create user guides for each skill
6. **Iterate** - Gather feedback and refine

---

## Success Metrics

These skills will be considered successful when:

1. ✅ Users can easily understand their current permission state
2. ✅ New projects can be set up with secure defaults in under 1 minute
3. ✅ Common permission operations require no manual JSON editing
4. ✅ Permission errors are rare and easy to diagnose
5. ✅ Team permission sharing is seamless via git
6. ✅ Enterprise policies are clearly visible and respected

---

*Document Version: 2.1*
*Last Updated: 2025-10-19*
*Status: Architecture Finalized - npx-only Distribution*
*Change Log:*
- *v2.0 - Switched from Python to Node/TypeScript, added hybrid CLI + Skills architecture*
- *v2.1 - Clarified npx-only distribution (no global install), removed npm install -g references*
