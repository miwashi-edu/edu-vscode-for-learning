# edu-vscode-for-learning

## Create the Profile
```bash
#
code --profile "Learning" ~/my-project
```
If "Learning" doesn't exist yet, this creates a blank profile and opens `my-project` with it.

## Switch to the Profile
```bash
#
code --profile "Learning"
```

## See Existing Profiles
> There is no official `--list-profiles` CLI flag (despite what you may read elsewhere). Use the UI instead:
`Cmd+Shift+P` → `Profiles: Switch Profile`

## Open Settings for the Active Profile
`Cmd+Shift+P` → `Preferences: Open User Settings (JSON)`
This opens the `settings.json` for whichever profile is currently active — so make sure "Learning" is selected first.

## Disable Suggestions & Completions
> Paste into `settings.json`. Merge with existing keys if the file isn't empty.
```json
{
  "editor.quickSuggestions": false,
  "editor.suggestOnTriggerCharacters": false,
  "editor.inlineSuggest.enabled": false,
  "editor.parameterHints.enabled": false,
  "editor.acceptSuggestionOnCommitCharacter": false,
  "editor.acceptSuggestionOnEnter": "off",
  "editor.snippetSuggestions": "none",
  "editor.wordBasedSuggestions": "off"
}
```

## Disable AI Extensions
**Option A — Copilot only, keep it installed but silent:**
```json
{
  "github.copilot.enable": {
    "*": false
  }
}
```
**Option B — kill any AI extension for this profile only:**
`Extensions` view → find the extension → ⚙ → `Disable (Workspace)` while the Learning profile is active

## Install Only What This Profile Needs
```bash
#
code --profile "Learning" --install-extension esbenp.prettier-vscode
```
Skip anything AI-related. No need to install Copilot, Copilot Chat, Codeium, Tabnine, etc. into this profile at all.

## Verify It Worked
Open any file in the profile and start typing. You should see no ghost text, no autocomplete popups, no parameter hints. Formatter (`Shift+Alt+F`), debugger, and Git integration should all still work normally.

## Switch Back to Your Real Profile
```bash
#
code --profile "Coding" ~/my-project
```

---
## What You Just Did — Without Any Magic
| Setting | Effect |
|---|---|
| `quickSuggestions: false` | No suggestion popup while you type |
| `suggestOnTriggerCharacters: false` | No suggestions on `.`, `(`, etc. |
| `inlineSuggest.enabled: false` | No Copilot-style ghost text |
| `parameterHints.enabled: false` | No function signature hints |
| `acceptSuggestionOnCommitCharacter` / `acceptSuggestionOnEnter` | Stops you from accidentally accepting a suggestion |
| `snippetSuggestions: none` | No snippet popups |
| `wordBasedSuggestions: off` | No suggestions pulled from words already in the file |
| `github.copilot.enable: false` | Kills Copilot completions specifically |

**Keep enabled:** syntax highlighting, formatter, debugger, Git integration — none of these "help" you write the answer, they just make raw typing less painful.

---
> **A note on `--profile`:** the flag only *selects or creates* a profile — it doesn't configure one. Settings, extension state, and keybindings for a profile are still set through the UI (Settings JSON, Extensions view) once you've switched into it. There's no full command-line profile editor, which is why this tutorial switches into the profile first, then edits its settings.
