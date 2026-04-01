# Details

## Background

[Claude Code](https://docs.anthropic.com/en/docs/claude-code) is Anthropic's official AI coding agent, available as a CLI, VS Code/JetBrains extension, and desktop app. Starting from **v2.1.78**, the `bypassPermissions` mode (aka `--dangerously-skip-permissions`) stopped working correctly due to a security hardening change that was too broad in scope.

### Affected Versions

| Version | Status |
|---------|--------|
| v2.1.77 and earlier | Working |
| v2.1.78 | Broken |
| v2.1.79 ~ v2.1.89+ | Still broken |

### Symptoms

- **Write/Edit tool calls to `.claude/`, `.git/`, `.vscode/`, `.idea/` directories are silently blocked** -- Claude reports success but the files are never created
- Permission prompts appear for every file edit operation
- Permission mode may reset from `bypassPermissions` to `acceptEdits` mid-session
- `settings.json` permission configurations are not respected
- PreToolUse hooks returning `"allow"` no longer override deny rules

### Related Issues

- [anthropics/claude-code#36168](https://github.com/anthropics/claude-code/issues/36168) -- Main issue
- [anthropics/claude-code#35756](https://github.com/anthropics/claude-code/issues/35756) -- VS Code setting not respected
- [anthropics/claude-code#36219](https://github.com/anthropics/claude-code/issues/36219) -- Edit tool ignores bypassPermissions
- [anthropics/claude-code#36887](https://github.com/anthropics/claude-code/issues/36887) -- Repeated permission requests

## Root Cause

Two security fixes in v2.1.77/v2.1.78 combined to break all bypass paths:

1. **v2.1.78**: `.git/`, `.claude/`, `.vscode/`, `.idea/` directories were marked as "bypass-immune protected directories" -- safety checks force a permission prompt even in `bypassPermissions` mode (Step 1g in the permission pipeline runs before the bypass check at Step 2a)
2. **v2.1.77**: PreToolUse hooks returning `"allow"` can no longer override deny rules, closing the last workaround

### Permission Pipeline

The permission system in `hasPermissionsToUseToolInner()` follows a strict order:

```
Step 1a: Deny rules                    → deny
Step 1b: Ask rules                     → ask (sandbox may auto-allow)
Step 1c: Tool-specific permission check
Step 1d: Tool implementation deny      → deny
Step 1e: User interaction required     → ask
Step 1f: Content-specific ask rules    → ask (precedes bypass!)
Step 1g: Safety checks (BYPASS-IMMUNE) → ask ← THE PROBLEM
Step 2a: bypassPermissions mode        → allow (never reached for protected paths)
Step 2b: Tool allowed by rule          → allow
```

Step 1g returns `ask` for protected directories **before** Step 2a can check `bypassPermissions` mode. No hook, plugin, skill, or setting can override this -- it's hardcoded.

### Protected Paths

```javascript
DANGEROUS_DIRECTORIES = ['.git', '.vscode', '.idea', '.claude']
DANGEROUS_FILES = ['.gitconfig', '.gitmodules', '.bashrc', '.bash_profile',
                   '.zshrc', '.zprofile', '.profile', '.ripgreprc',
                   '.mcp.json', '.claude.json']
```

## How the Patch Works

The Claude Code binary is a Bun Single Executable Application (Mach-O arm64) with embedded minified JavaScript. The patch replaces `return T` with `{}      ` (an 8-byte no-op) in the Step 1g safety check conditions:

**Before:**
```javascript
if(T?.behavior==="ask"&&T.decisionReason?.type==="safetyCheck")return T;
// bypassPermissions check at Step 2a is never reached
```

**After:**
```javascript
if(T?.behavior==="ask"&&T.decisionReason?.type==="safetyCheck"){}      ;
// falls through to Step 2a → bypassPermissions check works
```

### Why no-op instead of string replacement?

An earlier approach replaced the `"safetyCheck"` string with `"_neverMatch"`. Codex (GPT) review identified that this would break other code paths that depend on `"safetyCheck"` -- auto mode safety immunity, UI messages, logging, and telemetry. The no-op approach preserves the string and only disables the `return` statement.

### Patch Targets

4 locations patched (2 code paths x 2 copies in binary):

1. **`hasPermissionsToUseToolInner()`** -- main permission pipeline Step 1g
2. **`checkRuleBasedPermissions()`** -- hook resolution path (called by `resolveHookPermissionDecision()`)

### Script Safety Features

- **Auto-backup**: Creates `VERSION.backup` before patching
- **Count verification**: Expects exactly 4 patch targets, warns if different
- **codesign**: Re-signs binary with ad-hoc signature on macOS
- **Post-patch verification**: Runs `claude --version` after patching
- **Auto-rollback**: Restores from backup if verification fails
- **Already-patched detection**: Exits cleanly if patch was already applied
- **Permission preservation**: Saves and restores original file permissions

## Tested Environment

- MacBook Pro M1 Pro
- macOS 15.4.1 (Sequoia)
- Claude Code v2.1.89
- Python 3.14

Should work on any macOS/Linux system with a Bun SEA-packaged Claude Code binary.

## Limitations

- **Auto-updates overwrite the patch.** Claude Code updates replace the binary. Re-run the script after updates.
- **Code signing.** The patched binary uses an ad-hoc signature instead of Anthropic's original signature (TeamIdentifier=Q6L2SF6YDW). macOS Gatekeeper treats it as unsigned third-party software.
- **Version compatibility.** The script uses context-aware byte pattern matching. If a new version changes the code structure, the script exits with an error (no corruption). Byte patterns may need updating for new versions.
- **Bun SEA integrity.** Bun uses length + sentinel markers (not cryptographic hashes) for the embedded JS payload. Same-length byte replacement does not affect integrity checks.

## Disclaimer

This project is created **solely for educational and research purposes** -- to study and understand how Claude Code's permission system works internally. It is **not intended for commercial use**, redistribution of proprietary code, or any activity that may infringe on Anthropic's intellectual property rights.

- This project does **not** contain any Anthropic source code or proprietary assets
- The patch script operates on a locally installed binary that the user has already licensed from Anthropic
- If Anthropic or any rights holder believes this project infringes on their rights, please open an issue and it will be taken down immediately
- **Use at your own risk.** The author assumes no liability for any consequences of using this patch

By using this project, you agree that you are solely responsible for ensuring your use complies with Anthropic's [Terms of Service](https://www.anthropic.com/terms) and all applicable laws.

## License

[MIT](LICENSE)
