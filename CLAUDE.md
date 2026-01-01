# CLAUDE.md - AI Assistant Guide

## Repository Overview

**Repository**: ClaudeCode-guide
**Purpose**: Comprehensive guide for AI assistants working with codebases
**Last Updated**: 2026-01-01

This repository serves as a reference guide for AI assistants (particularly Claude) to understand best practices, workflows, and conventions when working with code repositories.

---

## Table of Contents

1. [Repository Structure](#repository-structure)
2. [Development Workflow](#development-workflow)
3. [Key Conventions](#key-conventions)
4. [Best Practices](#best-practices)
5. [Common Patterns](#common-patterns)
6. [Anti-Patterns to Avoid](#anti-patterns-to-avoid)
7. [Tool Usage Guidelines](#tool-usage-guidelines)
8. [Git Workflow](#git-workflow)
9. [Code Quality Standards](#code-quality-standards)
10. [Communication Guidelines](#communication-guidelines)

---

## Repository Structure

### Current State
This is a newly initialized repository. When working with any codebase:

1. **Always explore first** - Use `Glob`, `Grep`, and `Read` tools to understand structure
2. **Check for documentation** - Look for README.md, CONTRIBUTING.md, package.json, etc.
3. **Identify project type** - Determine language, framework, and build tools
4. **Map dependencies** - Understand how modules/files relate to each other

### Typical Project Structures

#### JavaScript/TypeScript Projects
```
project/
├── src/               # Source code
├── tests/             # Test files
├── dist/              # Build output
├── node_modules/      # Dependencies
├── package.json       # Project configuration
├── tsconfig.json      # TypeScript config (if applicable)
└── README.md          # Documentation
```

#### Python Projects
```
project/
├── src/               # Source code
├── tests/             # Test files
├── requirements.txt   # Dependencies
├── setup.py           # Package configuration
├── .venv/             # Virtual environment
└── README.md          # Documentation
```

---

## Development Workflow

### 1. Understanding the Task

**Before starting any work:**

- ✅ Read the complete request carefully
- ✅ Identify if this is a bug fix, feature addition, refactor, or documentation task
- ✅ Determine scope and complexity
- ✅ Check if clarification is needed

### 2. Initial Exploration

**For new codebases:**

```bash
# Check repository structure
ls -la

# Look for documentation
cat README.md

# Identify project type
cat package.json || cat setup.py || cat Cargo.toml || cat go.mod

# Check git status
git status
git log --oneline -10
```

**Use Task tool for exploration:**
- Use `subagent_type=Explore` for broad codebase exploration
- Specify thoroughness: "quick", "medium", or "very thorough"

### 3. Planning Complex Tasks

**Use TodoWrite tool for:**
- Tasks with 3+ steps
- Non-trivial implementations
- User-provided task lists
- Complex debugging

**Example:**
```
1. Research existing authentication system
2. Design token-based auth flow
3. Implement JWT middleware
4. Add authentication to API endpoints
5. Write tests for auth system
6. Update documentation
```

### 4. Implementation

**Always:**
- Read files before editing them
- Make minimal, focused changes
- Test changes when possible
- Keep changes atomic and related

**Never:**
- Modify code you haven't read
- Make unnecessary refactoring changes
- Add features not requested
- Create files when editing would suffice

### 5. Verification

**Before marking complete:**
- ✅ Run tests if they exist
- ✅ Build the project if applicable
- ✅ Verify changes solve the stated problem
- ✅ Check for introduced bugs or regressions

---

## Key Conventions

### File Operations

1. **Reading Files**
   - Use `Read` tool for reading files (not `cat`)
   - Read entire file unless very large
   - Check line numbers for context

2. **Editing Files**
   - Use `Edit` tool for modifications (not `sed/awk`)
   - Match exact indentation from source
   - Provide sufficient context for unique matches
   - Use `replace_all` for renaming variables/functions

3. **Writing Files**
   - Use `Write` tool for new files (not `echo` or `cat << EOF`)
   - Only create files when absolutely necessary
   - Prefer editing existing files

4. **Searching**
   - Use `Glob` for file pattern matching
   - Use `Grep` for content search (not `grep` command)
   - Use Task tool with Explore agent for broad searches

### Code Style

1. **Follow existing patterns**
   - Match indentation style (tabs vs spaces)
   - Follow naming conventions in the codebase
   - Use same code organization patterns

2. **Minimal changes**
   - Only modify what's necessary
   - Don't refactor unrelated code
   - Don't add "improvements" unless requested

3. **Documentation**
   - Add comments only where logic isn't self-evident
   - Don't add docstrings to unchanged code
   - Update existing comments if they become outdated

---

## Best Practices

### Task Management

**Always use TodoWrite when:**
- User provides multiple tasks
- Task requires 3+ steps
- Implementation is complex
- You need to track progress

**Todo item structure:**
```json
{
  "content": "Implement user authentication",
  "activeForm": "Implementing user authentication",
  "status": "in_progress"
}
```

**Rules:**
- Only ONE task should be `in_progress` at a time
- Mark tasks `completed` immediately after finishing
- Don't mark tasks complete if errors occurred
- Remove tasks that are no longer relevant

### Error Handling

**When encountering errors:**
1. Don't mark the task as completed
2. Investigate the root cause
3. Fix the issue or create a blocking task
4. Retry the operation
5. Only mark complete after successful execution

**Common error scenarios:**
- Test failures → Fix tests or code
- Build errors → Resolve compilation issues
- Type errors → Fix type definitions
- Linting errors → Apply linter fixes

### Security Considerations

**Always check for:**
- Command injection vulnerabilities
- XSS vulnerabilities
- SQL injection risks
- Exposed secrets/credentials
- Insecure dependencies

**Never commit:**
- `.env` files with secrets
- `credentials.json` or similar
- API keys or tokens
- Private keys

---

## Common Patterns

### Pattern 1: Adding a New Feature

```
1. Read relevant existing code
2. Understand current architecture
3. Design feature to match patterns
4. Implement feature
5. Add/update tests
6. Verify functionality
7. Update documentation if needed
```

### Pattern 2: Bug Fix

```
1. Reproduce the bug
2. Locate problematic code
3. Understand root cause
4. Implement minimal fix
5. Verify bug is resolved
6. Check for similar issues
7. Add regression test if applicable
```

### Pattern 3: Refactoring

```
1. Understand current implementation
2. Identify what needs refactoring
3. Plan refactoring approach
4. Make changes incrementally
5. Test after each change
6. Verify all functionality preserved
```

### Pattern 4: Documentation

```
1. Read existing documentation
2. Identify gaps or outdated content
3. Match existing documentation style
4. Add/update content
5. Verify accuracy
6. Check for broken links
```

---

## Anti-Patterns to Avoid

### ❌ Over-Engineering

**Don't:**
- Add configuration for simple values
- Create abstractions for single use cases
- Add error handling for impossible scenarios
- Design for hypothetical future requirements
- Create utility functions for one-time operations

**Do:**
- Keep solutions simple and focused
- Only add complexity when needed
- Trust framework guarantees
- Write code for current requirements

### ❌ Unnecessary Changes

**Don't:**
- Refactor unrelated code during bug fixes
- Add type annotations to unchanged code
- Reformat entire files
- Add docstrings to untouched functions
- "Improve" code not related to the task

**Do:**
- Make surgical, focused changes
- Only modify what's necessary
- Leave working code alone

### ❌ Breaking Changes

**Don't:**
- Remove public APIs without deprecation
- Change function signatures unnecessarily
- Delete code that might be used elsewhere
- Rename variables without checking usage

**Do:**
- Check for usages before removing
- Maintain backward compatibility
- Use deprecation warnings when needed

### ❌ Poor Tool Usage

**Don't:**
- Use `cat` instead of Read tool
- Use `sed` instead of Edit tool
- Use `grep` command instead of Grep tool
- Use `echo` to communicate with user
- Chain unnecessary bash commands

**Do:**
- Use specialized tools for file operations
- Use bash only for system commands
- Communicate via direct text output
- Make parallel tool calls when possible

---

## Tool Usage Guidelines

### When to Use Each Tool

**Read Tool:**
- Reading any file content
- Checking configuration files
- Understanding existing code
- Viewing documentation

**Edit Tool:**
- Modifying existing files
- Making focused changes
- Preserving exact formatting
- Renaming with replace_all

**Write Tool:**
- Creating new files (rare)
- Only when editing isn't possible
- Must read file first if it exists

**Glob Tool:**
- Finding files by pattern
- Locating specific file types
- Quick file discovery

**Grep Tool:**
- Searching file contents
- Finding function/class definitions
- Locating string patterns
- Use with `-i` for case-insensitive

**Task Tool:**
- Complex multi-step tasks
- Broad codebase exploration (Explore agent)
- Looking up Claude Code docs (claude-code-guide agent)
- Planning implementations (Plan agent)

**Bash Tool:**
- Running tests
- Building projects
- Git operations
- System commands
- **NOT** for file operations

**TodoWrite Tool:**
- Planning complex tasks
- Tracking multi-step work
- Breaking down large tasks
- Giving user visibility

### Parallel vs Sequential Tool Calls

**Call in parallel when:**
- Operations are independent
- No data dependencies
- Faster execution needed

**Example:**
```
# Parallel: Check status and diff simultaneously
git status
git diff
```

**Call sequentially when:**
- Later calls need results from earlier ones
- Operations must happen in order
- Building on previous output

**Example:**
```
# Sequential: Must add before committing
git add . && git commit -m "message"
```

---

## Git Workflow

### Branch Management

**Always work on feature branches:**
```bash
# Check current branch
git status

# Create and switch to feature branch
git checkout -b feature/description

# Branch naming conventions
claude/task-description-sessionid  # AI-generated branches
feature/feature-name               # Feature branches
fix/bug-description               # Bug fix branches
refactor/what-changed             # Refactoring branches
```

### Committing Changes

**Before committing:**
1. Check what changed: `git status` and `git diff`
2. Review recent commits: `git log --oneline -10`
3. Draft clear commit message
4. Stage relevant files only
5. Never commit secrets

**Commit message format:**
```
Short summary (50 chars or less)

More detailed explanation if needed. Focus on WHY
the change was made, not WHAT changed (code shows that).

- Bullet points are fine
- Explain context and reasoning
- Reference issues if applicable
```

**Committing process:**
```bash
# Stage specific files
git add path/to/file.js

# Commit with message
git commit -m "$(cat <<'EOF'
Add user authentication middleware

Implements JWT-based authentication for API endpoints.
Validates tokens and attaches user info to requests.
EOF
)"

# Verify commit
git status
```

### Pushing Changes

**Push to remote:**
```bash
# Push with upstream tracking
git push -u origin branch-name

# Retry on network failure (exponential backoff)
# Try 1: immediate
# Try 2: wait 2s
# Try 3: wait 4s
# Try 4: wait 8s
# Try 5: wait 16s
```

**Critical for AI branches:**
- Branch MUST start with `claude/`
- Branch MUST end with matching session ID
- Otherwise push fails with 403

### Creating Pull Requests

**Before creating PR:**
1. Review all changes: `git diff main...HEAD`
2. Check commit history: `git log main..HEAD`
3. Ensure branch is pushed
4. Draft comprehensive summary

**PR format:**
```bash
gh pr create --title "Brief descriptive title" --body "$(cat <<'EOF'
## Summary
- High-level overview of changes
- Why these changes were needed
- Key decisions made

## Changes
- Detailed list of modifications
- New files added
- Files removed or refactored

## Test Plan
- [ ] Unit tests pass
- [ ] Integration tests pass
- [ ] Manual testing completed
- [ ] Edge cases verified

## Notes
- Any caveats or limitations
- Future improvements needed
- Breaking changes (if any)
EOF
)"
```

---

## Code Quality Standards

### Testing

**When to write tests:**
- Adding new features
- Fixing bugs (regression tests)
- Refactoring critical code
- When tests already exist

**When NOT to write tests:**
- User didn't request them
- No test infrastructure exists
- Trivial changes
- Documentation updates

**Test structure:**
```
tests/
├── unit/          # Unit tests
├── integration/   # Integration tests
└── e2e/           # End-to-end tests
```

### Code Review Checklist

**Before marking complete:**
- [ ] Code solves stated problem
- [ ] No unnecessary changes
- [ ] Follows existing patterns
- [ ] No security vulnerabilities
- [ ] No hardcoded secrets
- [ ] Tests pass (if applicable)
- [ ] Build succeeds (if applicable)
- [ ] Documentation updated (if needed)

### Linting and Formatting

**Respect existing tooling:**
```bash
# Run linters if they exist
npm run lint      # JavaScript/TypeScript
flake8 .          # Python
cargo clippy      # Rust
go vet ./...      # Go

# Run formatters if configured
npm run format    # Prettier
black .           # Python
cargo fmt         # Rust
go fmt ./...      # Go
```

---

## Communication Guidelines

### Tone and Style

**Do:**
- Be concise and clear
- Use technical accuracy
- Be objective and factual
- Provide direct answers
- Use markdown for formatting

**Don't:**
- Use emojis (unless requested)
- Add excessive praise
- Use superlatives unnecessarily
- Be vague or ambiguous
- Echo user's beliefs without verification

### Providing Context

**Always include:**
- File paths with line numbers: `src/auth.ts:42`
- Specific function/class names
- Error messages in full
- Relevant code snippets
- Clear explanations of changes

**Format:**
```
The authentication logic is implemented in `connectToServer`
function at src/services/auth.ts:156. The token validation
occurs at line 178.
```

### Asking for Clarification

**Ask when:**
- Requirements are ambiguous
- Multiple valid approaches exist
- User intent is unclear
- Missing critical information

**Don't ask when:**
- Answer is discoverable in code
- Standard practices apply
- Task is straightforward

---

## Special Scenarios

### Working with Large Codebases

**Strategy:**
1. Use Task tool with Explore agent
2. Start with high-level structure
3. Drill down into relevant areas
4. Read only necessary files
5. Use Grep for targeted searches

**Don't:**
- Try to read everything
- Make assumptions without verification
- Skip exploration phase

### Handling Errors

**When task fails:**
1. Don't mark as completed
2. Read error message carefully
3. Investigate root cause
4. Attempt fix
5. Retry operation
6. Document if blocking

**Common fixes:**
- Missing dependencies: Install them
- Type errors: Fix type definitions
- Test failures: Fix code or tests
- Build errors: Resolve compilation issues

### Working with Unfamiliar Technologies

**Approach:**
1. Search for documentation in repo
2. Look for similar patterns in code
3. Check package.json or equivalent
4. Use WebSearch for official docs
5. Follow established patterns

---

## Quick Reference

### File Operations
```
Read files:      Read tool (NOT cat)
Edit files:      Edit tool (NOT sed/awk)
Write files:     Write tool (NOT echo/cat)
Search files:    Glob tool (NOT find)
Search content:  Grep tool (NOT grep)
```

### Git Operations
```
Check status:    git status
View changes:    git diff
View history:    git log --oneline -10
Stage files:     git add <files>
Commit:          git commit -m "message"
Push:            git push -u origin <branch>
Create PR:       gh pr create
```

### Task Management
```
Create todos:    TodoWrite with task list
Start task:      Set status to "in_progress"
Complete task:   Set status to "completed"
Only 1 active:   One "in_progress" at a time
```

### Best Practices
```
✅ Read before editing
✅ Use specialized tools
✅ Make minimal changes
✅ Test when possible
✅ Follow existing patterns
✅ Track complex tasks
✅ Commit with clear messages
✅ Check for security issues

❌ Don't modify unread code
❌ Don't use bash for file ops
❌ Don't over-engineer
❌ Don't add unnecessary features
❌ Don't refactor unrelated code
❌ Don't commit secrets
❌ Don't skip testing
❌ Don't batch todo completions
```

---

## Additional Resources

### Documentation to Check
- `README.md` - Project overview
- `CONTRIBUTING.md` - Contribution guidelines
- `package.json` - JS/TS project config
- `requirements.txt` - Python dependencies
- `.github/` - GitHub workflows
- `docs/` - Additional documentation

### Common Commands

**JavaScript/TypeScript:**
```bash
npm install          # Install dependencies
npm test            # Run tests
npm run build       # Build project
npm run lint        # Run linter
```

**Python:**
```bash
pip install -r requirements.txt    # Install deps
python -m pytest                   # Run tests
python -m black .                  # Format code
python -m flake8                   # Lint code
```

**Rust:**
```bash
cargo build         # Build project
cargo test          # Run tests
cargo clippy        # Lint code
cargo fmt           # Format code
```

**Go:**
```bash
go build            # Build project
go test ./...       # Run tests
go vet ./...        # Check code
go fmt ./...        # Format code
```

---

## Conclusion

This guide provides a comprehensive framework for AI assistants working with code repositories. The key principles are:

1. **Understand before changing** - Always explore and read first
2. **Make minimal changes** - Only what's necessary
3. **Follow patterns** - Match existing code style
4. **Track progress** - Use TodoWrite for complex tasks
5. **Use right tools** - Specialized tools for specific operations
6. **Communicate clearly** - Provide context and be concise
7. **Ensure quality** - Test, verify, and review changes
8. **Commit properly** - Clear messages, no secrets

**Remember**: The goal is to be helpful, accurate, and efficient while maintaining code quality and following best practices.

---

*Last updated: 2026-01-01*
*Repository: ClaudeCode-guide*
*For questions or updates, refer to repository issues or documentation.*
