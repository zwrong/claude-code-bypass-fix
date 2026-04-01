# Claude Code `bypassPermissions` Fix

A binary patch to fix the `bypassPermissions` (`--dangerously-skip-permissions`) regression in Claude Code v2.1.78+.

## Background

[Claude Code](https://docs.anthropic.com/en/docs/claude-code) is Anthropic's official AI coding agent, available as a CLI, VS Code/JetBrains extension, and desktop app. Starting from **v2.1.78**, the `bypassPermissions` mode (aka `--dangerously-skip-permissions`) stopped working correctly due to a security hardening change that was too broad in scope.

### The Problem

Since v2.1.78, even with `bypassPermissions` mode enabled:

- **Write/Edit tool calls to `.claude/`, `.git/`, `.vscode/`, `.idea/` directories are silently blocked** -- Claude reports success but the files are never created
- Permission prompts appear for every file edit operation
- Permission mode may reset from `bypassPermissions` to `acceptEdits` mid-session
- `settings.json` permission configurations are not respected

| Version | Status |
|---------|--------|
| v2.1.77 and earlier | Working |
| v2.1.78 | Broken |
| v2.1.79 ~ v2.1.89+ | Still broken |

### Root Cause

Two security fixes in v2.1.77/v2.1.78 combined to break all bypass paths:

1. **v2.1.78**: `.git/`, `.claude/`, `.vscode/`, `.idea/` directories were marked as "bypass-immune protected directories" -- safety checks force a permission prompt even in `bypassPermissions` mode (Step 1g in the permission pipeline runs before the bypass check at Step 2a)
2. **v2.1.77**: PreToolUse hooks returning `"allow"` can no longer override deny rules, closing the last workaround

### Related Issues

- [anthropics/claude-code#36168](https://github.com/anthropics/claude-code/issues/36168) -- Main issue
- [anthropics/claude-code#35756](https://github.com/anthropics/claude-code/issues/35756) -- VS Code setting not respected
- [anthropics/claude-code#36219](https://github.com/anthropics/claude-code/issues/36219) -- Edit tool ignores bypassPermissions
- [anthropics/claude-code#36887](https://github.com/anthropics/claude-code/issues/36887) -- Repeated permission requests

## Quick Start

### Option 1: Give FIX.md to an AI Agent

Copy the contents of [`FIX.md`](FIX.md) and paste it to any AI coding agent (Claude Code, Cursor, Copilot, etc.). The agent will automatically create the patch script, execute it, and verify the fix.

### Option 2: Run manually

```bash
git clone https://github.com/YOUR_USERNAME/claude-code-bypass-fix.git
cd claude-code-bypass-fix

# Copy the patch script from FIX.md (the Python code block), save as patch-bypass.py, then:
python3 patch-bypass.py
```

## How It Works

The Claude Code binary (a Bun Single Executable Application) contains minified JavaScript with the permission logic. The patch replaces `return T` with `{}      ` (an 8-byte no-op) in two safety check conditions:

**Before (Step 1g blocks bypass mode):**
```javascript
if(T?.behavior==="ask"&&T.decisionReason?.type==="safetyCheck")return T;
// bypassPermissions check never reached for protected paths
```

**After (Step 1g becomes no-op, falls through to bypass check):**
```javascript
if(T?.behavior==="ask"&&T.decisionReason?.type==="safetyCheck"){}      ;
// now falls through to Step 2a bypassPermissions check
```

The `"safetyCheck"` string is preserved, so auto mode safety, UI messages, logging, and telemetry are unaffected. Only the `bypassPermissions` code path behavior changes.

**4 locations patched** (2 code paths x 2 copies in binary):
1. `hasPermissionsToUseToolInner()` -- main permission pipeline
2. `checkRuleBasedPermissions()` -- hook resolution path

## Verification

After patching, verify by starting a new Claude Code session:

```bash
claude --dangerously-skip-permissions
```

Then ask Claude to write a file to `.claude/`:

```
Write "hello" to .claude/test.txt using the Write tool, then run: cat .claude/test.txt
```

**Success**: The file exists and contains "hello".
**Failure**: The file does not exist (Claude may falsely claim success -- always verify with `cat`).

Clean up: `rm .claude/test.txt`

## Recovery

If something goes wrong after patching:

```bash
# Method 1: Restore from backup (created automatically by the script)
cp ~/.local/share/claude/versions/YOUR_VERSION.backup ~/.local/share/claude/versions/YOUR_VERSION
codesign --force --sign - ~/.local/share/claude/versions/YOUR_VERSION   # macOS only

# Method 2: Reinstall
npm install -g @anthropic-ai/claude-code
```

## Limitations

- **Auto-updates overwrite the patch.** Re-run the script after Claude Code updates.
- **Code signing.** The patched binary uses an ad-hoc signature instead of Anthropic's original signature. macOS Gatekeeper treats it as unsigned third-party software.
- **Version compatibility.** The script uses context-aware byte pattern matching. If a new version changes the surrounding code, the script will safely exit with an error (no corruption). You may need to update the byte patterns for new versions.

## Tested Environment

- MacBook Pro M1 Pro
- macOS 15.4.1 (Sequoia)
- Claude Code v2.1.89
- Python 3.14

Should work on any macOS/Linux system with a Bun SEA-packaged Claude Code binary.

## Disclaimer

This patch modifies the Claude Code binary to remove safety checks for protected directories when `bypassPermissions` mode is active. Use at your own risk. This is **not** an official Anthropic tool or endorsed workaround.

By using this patch, you acknowledge that:
- You understand the security implications of disabling directory protection
- You are responsible for any consequences of running a modified binary
- This may break with future Claude Code updates

## License

[MIT](LICENSE)
