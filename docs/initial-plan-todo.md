# Claude Permission Management Skills - Implementation Todos

This document tracks all actionable tasks for implementing the Claude Permission Management Skills Suite.

## Project Setup

### npm Package Setup

- [ ] Initialize npm package `claude-perms`
  - [ ] Run `npm init` with proper metadata
  - [ ] Set package name, version, description
  - [ ] Configure bin entry point
  - [ ] Set up repository and license
- [ ] Set up TypeScript
  - [ ] Install TypeScript and types: `typescript @types/node`
  - [ ] Create `tsconfig.json` with proper settings
  - [ ] Configure build output to `dist/`
  - [ ] Set up source maps for debugging
- [ ] Install core dependencies
  - [ ] `commander` - CLI framework
  - [ ] `zod` - Schema validation
  - [ ] `chalk` - Terminal colors
  - [ ] `fast-glob` or `minimatch` - Glob pattern matching
  - [ ] `cosmiconfig` - Config file discovery
  - [ ] `inquirer` - Interactive prompts
- [ ] Install dev dependencies
  - [ ] `vitest` - Testing framework
  - [ ] `tsx` - TypeScript execution
  - [ ] `@types/*` packages as needed
  - [ ] `prettier` and `eslint` - Code formatting/linting
- [ ] Create directory structure
  - [ ] Create `src/` directory
  - [ ] Create `src/commands/` directory
  - [ ] Create `src/core/` directory
  - [ ] Create `src/utils/` directory
  - [ ] Create `src/templates/` directory
  - [ ] Create `bin/` directory
- [ ] Set up build system
  - [ ] Configure TypeScript compilation
  - [ ] Add build script to package.json
  - [ ] Add watch mode for development
  - [ ] Test executable with `node dist/cli.js`
- [ ] Set up testing framework
  - [ ] Configure vitest
  - [ ] Create test directory structure
  - [ ] Write example test
  - [ ] Add test script to package.json
- [ ] Set up version control
  - [ ] Initialize git repository
  - [ ] Create .gitignore (node_modules, dist, *.log)
  - [ ] Create README.md
  - [ ] Make initial commit

### Skills Directory Setup

- [ ] Create base skills directory structure at `~/.claude/skills/`
- [ ] Create directory for each skill (8 total)
- [ ] Create documentation template for SKILL.md files
- [ ] Plan skill invocation patterns (pure CLI vs hybrid)

---

## Phase 1: Essential Skills (Priority: High)

### Task 1.1: Implement permission-audit (Pure CLI)

**Status**: Not Started
**Priority**: Critical
**Estimated Time**: 4-6 hours
**Type**: 100% Deterministic CLI

#### CLI Implementation:

- [ ] Create `src/commands/audit.ts`
  - [ ] Define command interface using commander
  - [ ] Add `--format` option (table, json, yaml)
  - [ ] Add `--level` option (enterprise, user, project, local, all)
  - [ ] Add `--show-overrides` flag
- [ ] Implement core audit logic in `src/core/config.ts`
  - [ ] `readEnterpriseConfig()` - macOS and Linux paths
  - [ ] `readUserConfig()` - ~/.claude/settings.json
  - [ ] `readProjectConfig()` - .claude/settings.json
  - [ ] `readLocalConfig()` - .claude/settings.local.json
  - [ ] `mergeConfigs()` - Apply precedence logic
  - [ ] Track which level each permission comes from
- [ ] Create TypeScript types in `src/core/types.ts`
  - [ ] `PermissionConfig` interface
  - [ ] `HierarchyLevel` enum
  - [ ] `AuditResult` type
  - [ ] `PermissionSource` type
- [ ] Implement output formatting in `src/utils/output.ts`
  - [ ] Table formatter with chalk colors
  - [ ] JSON formatter
  - [ ] Add hierarchy indicators (🔒 🌍 📁 💻)
  - [ ] Show override chains
  - [ ] Highlight conflicts
- [ ] Handle edge cases
  - [ ] Missing config files (graceful degradation)
  - [ ] Malformed JSON (show error with line number)
  - [ ] Empty configs
  - [ ] Enterprise-only setups
- [ ] Add conflict detection
  - [ ] Find allow/deny conflicts
  - [ ] Identify shadowed rules
  - [ ] Show which level wins
- [ ] Write tests in `tests/commands/audit.test.ts`
  - [ ] Test with all 4 levels present
  - [ ] Test with only user global
  - [ ] Test with only project configs
  - [ ] Test with enterprise override
  - [ ] Test with empty/missing files
  - [ ] Test malformed JSON handling

#### Skill Wrapper:

- [ ] Create skill directory `~/.claude/skills/permission-audit/`
- [ ] Write SKILL.md with proper YAML frontmatter
  - [ ] Define name: "permission-audit"
  - [ ] Write clear description
  - [ ] Document CLI invocation pattern
  - [ ] Add context-aware explanation logic
- [ ] Document usage examples
  - [ ] CLI usage examples
  - [ ] Natural language skill invocations

---

### Task 1.2: Implement permission-init (Hybrid)

**Status**: Not Started
**Priority**: Critical
**Estimated Time**: 5-7 hours
**Type**: Hybrid (CLI + Skill)

#### CLI Implementation:

- [ ] Create `src/commands/init.ts`
  - [ ] Define command interface
  - [ ] Add `--template` option
  - [ ] Add `--yes` flag for non-interactive mode
  - [ ] Add `--security-level` option (strict/balanced/permissive)
- [ ] Implement project detection in `src/utils/project-detector.ts`
  - [ ] `detectProjectType()` function
  - [ ] Check for package.json (Node.js)
  - [ ] Check for requirements.txt/pyproject.toml (Python)
  - [ ] Check for go.mod (Go)
  - [ ] Check for pom.xml/build.gradle (Java)
  - [ ] Check for Cargo.toml (Rust)
  - [ ] Return detected types as array
- [ ] Implement interactive wizard using inquirer
  - [ ] Project type selection (if multiple detected)
  - [ ] Security level selection
  - [ ] Sensitive files scan with confirmation
  - [ ] Final config preview
- [ ] Create directory/file management
  - [ ] `ensureClaudeDir()` - Create .claude/ if needed
  - [ ] `createSettingsJson()` - Create .claude/settings.json
  - [ ] `createLocalSettings()` - Create .claude/settings.local.json
  - [ ] Atomic writes (write to temp, then rename)
- [ ] Implement git integration in `src/utils/git.ts`
  - [ ] `isGitRepo()` - Check for .git directory
  - [ ] `readGitignore()` - Parse existing .gitignore
  - [ ] `updateGitignore()` - Add .claude/settings.local.json
  - [ ] Don't duplicate entries
- [ ] Generate baseline configs
  - [ ] Load appropriate template based on project type
  - [ ] Merge with security level preferences
  - [ ] Scan directory for sensitive files
  - [ ] Add auto-detected deny patterns
- [ ] Write tests in `tests/commands/init.test.ts`
  - [ ] Test in non-git directory
  - [ ] Test in git repo
  - [ ] Test with existing .claude/ directory
  - [ ] Test with existing configs (don't overwrite)
  - [ ] Test each project type detection
  - [ ] Test --yes flag

#### Skill Wrapper:

- [ ] Create skill directory `~/.claude/skills/permission-init/`
- [ ] Write SKILL.md with proper YAML frontmatter
  - [ ] Define name: "permission-init"
  - [ ] Write clear description
  - [ ] Document how skill enhances CLI with context
  - [ ] Add intelligent project inference logic
- [ ] Document usage examples

---

### Task 1.3: Implement permission-deny (Hybrid)

**Status**: Not Started
**Priority**: Critical
**Estimated Time**: 4-6 hours
**Type**: Hybrid (CLI + Skill)

#### CLI Implementation:

- [ ] Create `src/commands/deny.ts`
  - [ ] Define command interface
  - [ ] Add positional `<pattern>` argument
  - [ ] Add `--level` option (user/project/local)
  - [ ] Add `--type` option (read/write/bash/tool)
  - [ ] Add `--template` option (secrets/commands/system)
- [ ] Create deny templates in `src/templates/deny/`
  - [ ] `secrets.json` - Common secret patterns
    - [ ] `**/.env*` patterns
    - [ ] `**/credentials.json`
    - [ ] `**/*.pem`, `**/*.key`
    - [ ] Database credentials
  - [ ] `commands.json` - Dangerous commands
    - [ ] `rm -rf *`
    - [ ] `git push --force`
    - [ ] `DROP DATABASE`, `DELETE FROM`
    - [ ] `chmod 777`, `chown`
  - [ ] `system.json` - System directories
    - [ ] `/etc/*`, `/sys/*`, `/proc/*`
    - [ ] System-critical paths
- [ ] Implement rule parser in `src/core/rule-parser.ts`
  - [ ] `categorizePattern()` - Detect type (file/command/tool)
  - [ ] `validateGlobPattern()` - Test glob validity
  - [ ] `inferDenyType()` - Auto-detect read/write/bash
  - [ ] Handle tool name detection
- [ ] Implement config merger in `src/core/config.ts`
  - [ ] `readConfig()` - Safe JSON parsing with error handling
  - [ ] `mergePermissions()` - Deep merge deny rules
  - [ ] `deduplicateRules()` - Remove duplicates
  - [ ] `writeConfig()` - Atomic write with backup
  - [ ] Preserve formatting when possible
- [ ] Add validation using zod
  - [ ] Define `PermissionConfigSchema`
  - [ ] Validate before writing
  - [ ] Check for allow/deny conflicts
  - [ ] Provide helpful error messages
- [ ] Implement backup system
  - [ ] Create `.claude/settings.json.backup`
  - [ ] Keep last N backups
  - [ ] Restore on write failure
- [ ] Add confirmation display
  - [ ] Show added rules
  - [ ] Show target file
  - [ ] Show effective scope
  - [ ] Highlight conflicts/warnings
- [ ] Write tests in `tests/commands/deny.test.ts`
  - [ ] Test file glob denials
  - [ ] Test command denials
  - [ ] Test tool denials
  - [ ] Test merging with existing rules
  - [ ] Test invalid patterns
  - [ ] Test template application
  - [ ] Test backup/restore

#### Skill Wrapper:

- [ ] Create skill directory `~/.claude/skills/permission-deny/`
- [ ] Write SKILL.md with proper YAML frontmatter
  - [ ] Define name: "permission-deny"
  - [ ] Write clear description
  - [ ] Document pattern understanding
  - [ ] Add intelligent level selection
  - [ ] Suggest related denials
- [ ] Document usage examples

---

## Phase 2: Management Skills (Priority: Medium)

### Task 2.1: Implement permission-allow

**Status**: Not Started
**Priority**: Medium
**Estimated Time**: 3-4 hours

#### Subtasks:

- [ ] Create skill directory `~/.claude/skills/permission-allow/`
- [ ] Write SKILL.md with proper YAML frontmatter
- [ ] Create templates for common allow patterns
  - [ ] Safe read operations (*.md, package.json, etc.)
  - [ ] Common build commands (npm install, pytest, etc.)
  - [ ] Safe tools (Read, Grep, Glob)
- [ ] Implement allow rule parser (similar to deny)
- [ ] Implement config merger for allow rules
- [ ] Add allowedTools configuration support
- [ ] Add validation (check for conflicts with deny rules)
- [ ] Test allow scenarios
- [ ] Document usage examples

---

### Task 2.2: Implement permission-validate

**Status**: Not Started
**Priority**: Medium
**Estimated Time**: 4-5 hours

#### Subtasks:

- [ ] Create skill directory `~/.claude/skills/permission-validate/`
- [ ] Write SKILL.md with proper YAML frontmatter
- [ ] Implement JSON syntax checker
  - [ ] Parse each config file
  - [ ] Report line numbers for errors
  - [ ] Suggest fixes for common issues
- [ ] Implement structure validator
  - [ ] Check for valid permission keys
  - [ ] Validate glob pattern syntax
  - [ ] Check array vs object types
- [ ] Implement conflict detector
  - [ ] Find allow/deny conflicts within same file
  - [ ] Find conflicts across hierarchy
  - [ ] Identify shadowed rules
- [ ] Implement unreachable rule detector
  - [ ] Find rules overridden by higher priority
  - [ ] Find rules contradicted by enterprise policy
- [ ] Create fix suggester
  - [ ] Suggest corrections for syntax errors
  - [ ] Suggest resolution for conflicts
  - [ ] Suggest cleanup for shadowed rules
- [ ] Format validation report
  - [ ] Group errors by severity (error/warning/info)
  - [ ] Show file and line number for each issue
  - [ ] Provide actionable suggestions
- [ ] Test validation scenarios
- [ ] Document usage examples

---

### Task 2.3: Implement permission-template

**Status**: Not Started
**Priority**: Medium
**Estimated Time**: 4-6 hours

#### Subtasks:

- [ ] Create skill directory `~/.claude/skills/permission-template/`
- [ ] Write SKILL.md with proper YAML frontmatter
- [ ] Create templates directory
  - [ ] Create `templates/web-dev-secure.json`
    - [ ] npm/yarn allow rules
    - [ ] .env deny rules
    - [ ] git operation ask rules
  - [ ] Create `templates/python-secure.json`
    - [ ] pip/venv allow rules
    - [ ] credentials deny rules
    - [ ] package installation ask rules
  - [ ] Create `templates/enterprise-strict.json`
    - [ ] Deny-by-default approach
    - [ ] Minimal explicit allows
    - [ ] Comprehensive denials
  - [ ] Create `templates/personal-permissive.json`
    - [ ] Broad allows
    - [ ] Minimal denials
    - [ ] Low friction setup
- [ ] Implement template selector UI
  - [ ] List available templates with descriptions
  - [ ] Allow preview before applying
  - [ ] Support custom template paths
- [ ] Implement template applicator
  - [ ] Read template file
  - [ ] Merge with existing config (don't replace)
  - [ ] Handle conflicts intelligently
  - [ ] Prompt for config level (user/project/local)
- [ ] Add template customization
  - [ ] Allow editing template before applying
  - [ ] Support variable substitution (project name, etc.)
- [ ] Test template scenarios
- [ ] Document each template's purpose and contents
- [ ] Document usage examples

---

## Phase 3: Advanced Skills (Priority: Low)

### Task 3.1: Implement permission-diff

**Status**: Not Started
**Priority**: Low
**Estimated Time**: 3-4 hours

#### Subtasks:

- [ ] Create skill directory `~/.claude/skills/permission-diff/`
- [ ] Write SKILL.md with proper YAML frontmatter
- [ ] Implement config comparator
  - [ ] Load two config files
  - [ ] Deep compare permission structures
  - [ ] Identify additions, deletions, modifications
- [ ] Implement diff formatters
  - [ ] Side-by-side view
  - [ ] Unified diff view
  - [ ] Effective merged result view
  - [ ] Override chain tracer
- [ ] Add filtering options
  - [ ] Show only differences
  - [ ] Show only specific permission types
  - [ ] Filter by severity
- [ ] Test diff scenarios
- [ ] Document usage examples

---

### Task 3.2: Implement permission-migrate

**Status**: Not Started
**Priority**: Low
**Estimated Time**: 3-4 hours

#### Subtasks:

- [ ] Create skill directory `~/.claude/skills/permission-migrate/`
- [ ] Write SKILL.md with proper YAML frontmatter
- [ ] Implement rule selector
  - [ ] Allow selecting specific permissions to migrate
  - [ ] Support selecting all permissions
  - [ ] Support selecting by type (allow/deny/ask)
- [ ] Implement migration operations
  - [ ] Copy: Duplicate to another level
  - [ ] Move: Transfer to another level
  - [ ] Promote: Move to higher priority
  - [ ] Demote: Move to lower priority
- [ ] Add safety checks
  - [ ] Confirm before removing from source
  - [ ] Prevent migrating to enterprise (read-only)
  - [ ] Check for conflicts at destination
- [ ] Test migration scenarios
- [ ] Document usage examples

---

## Testing & Quality Assurance

### General Testing Tasks

- [ ] Create test suite for all skills
  - [ ] Unit tests for helper functions
  - [ ] Integration tests for full skill workflows
  - [ ] Edge case testing
- [ ] Test cross-platform compatibility
  - [ ] Test on macOS
  - [ ] Test on Linux
  - [ ] Test on WSL
- [ ] Test permission scenarios
  - [ ] Test with all 4 hierarchy levels
  - [ ] Test with enterprise overrides
  - [ ] Test with missing files
  - [ ] Test with malformed JSON
- [ ] Performance testing
  - [ ] Test with large config files
  - [ ] Test with many glob patterns
  - [ ] Optimize slow operations

### Documentation Tasks

- [ ] Write README for skills suite
- [ ] Create usage guide for each skill
- [ ] Create troubleshooting guide
- [ ] Add examples for common scenarios
- [ ] Create quick reference card
- [ ] Document config file structure
- [ ] Document hierarchy precedence rules

---

## Deployment & Distribution

### npm Package Distribution

- [ ] Prepare package for npm
  - [ ] Ensure package.json is complete
  - [ ] Set proper entry points (bin, main, types)
  - [ ] Add keywords for discoverability
  - [ ] Write comprehensive README
  - [ ] Add LICENSE file
- [ ] Build for distribution
  - [ ] Run TypeScript compiler
  - [ ] Verify dist/ output
  - [ ] Test built executable
  - [ ] Check bundle size
- [ ] Publish to npm
  - [ ] Create npm account/login
  - [ ] Run `npm publish` (or `npm publish --dry-run` first)
  - [ ] Verify package page on npmjs.com
  - [ ] Test installation: `npx claude-perms@latest`
- [ ] Version management
  - [ ] Use semantic versioning (semver)
  - [ ] Tag releases in git
  - [ ] Maintain CHANGELOG.md
  - [ ] Document breaking changes
  - [ ] Update version in package.json before each release

### Skills Distribution

- [ ] Package skills for easy installation
- [ ] Create installation script `install-skills.sh`
  - [ ] Copy skills to ~/.claude/skills/
  - [ ] Verify Claude Code is installed
  - [ ] Run basic validation
  - [ ] Print success message with next steps
- [ ] Create uninstallation script `uninstall-skills.sh`
  - [ ] Remove ~/.claude/skills/permission-*
  - [ ] Optionally backup before removal
- [ ] Bundle with npm package (optional)
  - [ ] Include skills in npm package
  - [ ] Add `claude-perms install-skills` command
  - [ ] Auto-copy to ~/.claude/skills/

### User Onboarding

- [ ] Create getting started guide
- [ ] Create video tutorials (optional)
- [ ] Create example projects
- [ ] Set up support channels

---

## Maintenance & Iteration

### Ongoing Tasks

- [ ] Monitor Claude Code updates for API changes
- [ ] Gather user feedback
- [ ] Track common issues
- [ ] Prioritize feature requests
- [ ] Regular testing with latest Claude Code versions
- [ ] Update documentation as needed

---

## Success Criteria Checklist

Track overall project success:

- [ ] Users can understand current permissions (permission-audit works)
- [ ] New projects set up in <1 minute (permission-init works)
- [ ] No manual JSON editing needed for common operations
- [ ] Permission errors are rare and diagnosable
- [ ] Team sharing works seamlessly via git
- [ ] Enterprise policies are visible and respected
- [ ] All skills have comprehensive documentation
- [ ] All skills have passing tests
- [ ] Skills work across supported platforms

---

## Progress Tracking

### Phase 1 Progress: 0/3 Complete
- [ ] permission-audit (0%)
- [ ] permission-init (0%)
- [ ] permission-deny (0%)

### Phase 2 Progress: 0/3 Complete
- [ ] permission-allow (0%)
- [ ] permission-validate (0%)
- [ ] permission-template (0%)

### Phase 3 Progress: 0/2 Complete
- [ ] permission-diff (0%)
- [ ] permission-migrate (0%)

### Overall Progress: 0/8 Skills Complete (0%)

---

## Notes & Decisions

### Design Decisions

- **Use Node/TypeScript for CLI tool** (not Python)
  - Better ecosystem fit for Claude Code users
  - Native JSON handling, no parsing libraries needed
  - Simple npm distribution (`npx claude-perms`)
  - Avoid Python packaging fragmentation (pip/pipenv/poetry/uv/venv)
  - TypeScript provides type safety for configs
- **Hybrid architecture**: Pure CLI + Skills wrappers
  - CLI provides fast, deterministic operations
  - Skills add intelligence and natural language interface
  - Best of both worlds: speed + UX
- **Keep SKILL.md files concise**, put logic in CLI
  - Skills invoke CLI commands
  - Skills add context and recommendations
- **Always validate before writing configs**
  - Use zod for schema validation
  - TypeScript types catch errors at compile time
- **Create backups automatically**
  - Atomic writes (temp file → rename)
  - Keep last N backups
  - Auto-restore on failure
- **Fail safely with helpful errors**
  - Clear error messages
  - Show line numbers for JSON errors
  - Suggest fixes when possible

### Open Questions

- [ ] Should skills auto-detect when to run, or require explicit invocation?
- [ ] How to handle schema changes in future Claude Code versions?
- [ ] Should there be a "super-skill" that orchestrates all others?
- [ ] How to handle permission inheritance/composition?

### Future Enhancements

- [ ] Web UI for visual permission management
- [ ] Permission testing/simulation mode
- [ ] Import/export permission profiles
- [ ] Permission analytics/audit logs
- [ ] Integration with IDE plugins

---

*Document Version: 2.0*
*Last Updated: 2025-10-19*
*Status: Architecture Updated - Node/TypeScript Hybrid Approach*
*Change Log: v2.0 - Migrated from Python to Node/TypeScript, added CLI tool architecture, updated all implementation tasks*
