# AGENTS.md

Guidance for coding agents working in this repository.

## What this is

`vscode.nvim` is a Neovim colorscheme plugin: pure Lua, no build step, no dependencies. It ports VS Code's Dark Modern / Light Modern themes, with syntax colors from Dark+ / Light+. Plugin managers load the repo directly, so the repo layout *is* the runtime layout (`colors/`, `lua/`).

## Commands

```sh
tests/run.sh                          # diff highlights and palette keys against the committed snapshots
./lint.sh                             # StyLua check on all git-tracked Lua files

# regenerate a snapshot after an intentional color change (from the repo root), then read the diff
nvim --headless --clean --cmd "set rtp+=$PWD" -l tests/snapshot.lua dark >tests/snapshots/dark.txt
nvim --headless --clean --cmd "set rtp+=$PWD" -l tests/snapshot.lua light >tests/snapshots/light.txt
# after adding palette keys
nvim --headless --clean --cmd "set rtp+=$PWD" -l tests/palette.lua >tests/snapshots/palette.txt

git ls-files -z '*.lua' | xargs -0 stylua   # format all tracked Lua files
```

CI is `.github/workflows/test.yml`. It runs `tests/run.sh` against Ubuntu's packaged Neovim, and `./lint.sh` against the latest StyLua from npm (`@johnnymorganz/stylua-bin`). There is no linter beyond the StyLua check. Formatting uses StyLua with 4-space indentation (from `.editorconfig`) and StyLua's default double quotes. Format Lua after editing it, or CI fails.

To check anything visual, run Neovim with the plugin on `runtimepath` and reload it. Pass `"light"` or `"dark"` to `load()`, then use `:Inspect` to see which highlight groups apply under the cursor and `:hi SomeGroup` to see a group's resolved attributes:

```vim
:lua package.loaded["vscode.theme"] = nil
:lua package.loaded["vscode.colors"] = nil
:lua require("vscode").load("light")
:Inspect
:hi SomeGroup
```

Commits use conventional-commit prefixes (`feat:`, `fix:`, …).

## Architecture

Load path: `colors/vscode.lua` (what `:colorscheme vscode` runs) → `require('vscode').load(style?)` in `lua/vscode/init.lua`. `load()` then:

1. clears highlights
2. sets `vim.o.background` from `style` or `opts.style`
3. sets the terminal colors via `utils.terminal()`
4. calls `theme.set_highlights(opts)` and `theme.link_highlight()`
5. applies the user's `group_overrides` last

- **`lua/vscode/config.lua`**: the options table. `config.setup()` runs at require time with defaults, so `load()` works without a user `setup()` call. Legacy `vim.g.vscode_*` globals are read first and user opts override them. When adding an option, support both paths.
- **`lua/vscode/colors.lua`**: the palette. `get_colors()` returns one flat table holding **both** themes' colors (it never branches on `background`) and then merges `color_overrides`.
  - Keys look like `<theme>_<family>_<rank>`:
    - theme: `d_` or `l_`
    - family: one of 11 basic color names (black, white, gray, red, brown, orange, yellow, green, blue, purple, pink)
    - rank: 1000, 2000, 3000… from darkest to lightest within the family, by CIE L*
  - **Keys are stable: never renumber, rename, remove or reuse one.** Users reference them in `color_overrides` and `group_overrides`, and a reused name gives them a wrong color without any error. To add a color, give it a free rank between its L* neighbors (e.g. `d_gray_1500` between `d_gray_1000` and `d_gray_2000`, then `1250`, …). Gaps are fine.
  - Don't change an existing key's value to a different color either: add a new key and point the groups at it. Only a correction toward VS Code's own value for the same role may change a key in place, and that's a visible change for users.
  - `tests/snapshots/palette.txt` records every key and value. `tests/run.sh` fails if it differs; a removed or changed key is a breaking change and must be called out in the PR.
  - There are no semantic aliases, so overriding a key changes every use of that color.
- **`lua/vscode/theme.lua`**: about 1000 lines of `hl(...)` calls (`local hl = vim.api.nvim_set_hl`, line 1).
  - Sections, each with a comment header, in order: core UI → Treesitter → LSP semantic tokens → per-language → per-plugin. `theme.link_highlight()` holds legacy-name links.
  - Section comments name the VS Code color keys a group is derived from, e.g. `-- Bufferline (tab.*)`. Keep doing this.
  - Use palette keys only, never literal hex.
  - `default_fg` is `editor.foreground`. `editor_background` is `d_black_3000` / `l_white_3000`, or `"NONE"` when `opts.transparent`. Use these locals, not raw keys, wherever the editor's foreground or background is meant, so `transparent = true` keeps working.
- **`lua/vscode/utils.lua`**: maps the palette onto `vim.g.terminal_color_0..15` (VS Code's `terminal.ansi*`).
- **`lua/lualine/themes/vscode.lua`**: a separate lualine theme with its **own hardcoded hex palette**, independent of `colors.lua`. It branches on `vim.o.background` when it is required. Lualine finds it through `runtimepath`, not through `require('vscode')`. Palette changes don't reach it on their own.
- **Treesitter captures are used as-is.** The plugin ships no `after/queries` overrides. Where nvim-treesitter captures a token differently from VS Code's scopes (e.g. `async` as `@keyword.coroutine`, JSX components as `@tag`), accept upstream's capture. Don't add query overrides; color the existing capture groups in `theme.lua` instead.

### Light and dark

Every color attribute chooses its theme inline with a ternary:

```lua
fg = is_dark and c.d_blue_10000 or c.l_blue_4000
```

Never use a `d_` key on the light side or an `l_` key on the dark side. When an option condition is combined with a theme choice, parenthesise each arm:

```lua
bg = opts.transparent and editor_background or (is_dark and c.d_black_2000 or c.l_white_1000)
```

When groups share one value, compute it once into a local and loop over the group names (see the floating-border block near the end of `set_highlights`).

## Tests

The tests only detect changes. `tests/snapshots/{dark,light}.txt` list every highlight group `theme.lua` sets, and `tests/run.sh` diffs current output against them, running one `nvim` process per background.

- `tests/snapshot.lua` wraps `vim.api.nvim_set_hl` *before* `vscode.theme` is first required, so the theme's `local hl` binding picks up the wrapper. That records only the groups this plugin sets. `nvim_get_hl(0, {})` would also return Neovim's built-in defaults and churn the snapshots on every Neovim upgrade.
- It sets `vim.o.background` before loading. Assigning it afterwards would re-source the colorscheme and run the theme twice.
- `tests/palette.lua` prints every palette key with its value (sorted by theme, family and numeric rank) into `tests/snapshots/palette.txt`. On a mismatch `run.sh` lists the keys that were removed or changed value as BREAKING; if only keys were added, it says so and the snapshot just needs regenerating.
- Not covered: the lualine theme and `vim.g.terminal_color_*`.
- `run.sh` only checks. Regenerating a snapshot is a deliberate manual step (commands above). In a PR that changes colors, the snapshot diff is what gets reviewed, so check that it contains only the changes you meant to make.

## Checking the colors against VS Code

Target: Dark Modern / Light Modern on the `main` branch of `microsoft/vscode`. Never judge a color from memory or from an installed VS Code; read the current sources.

Last verified commit: `19202fa5a840df09446f3f1804fb5ecf3e6a9d9e` (2027-01-01). Step 4 says when to update this hash and date.

### 1. See what VS Code changed since then

Run this from the repo root with bash. It needs only `curl`, `git` and `diff`:

```bash
old=$(sed -n 's/^Last verified commit: `\([0-9a-f]*\)`.*/\1/p' AGENTS.md)
new=$(git ls-remote https://github.com/microsoft/vscode refs/heads/main | cut -f1)
dir=$(mktemp -d)
files="
extensions/git/package.json
extensions/theme-defaults/themes/dark_modern.json
extensions/theme-defaults/themes/dark_plus.json
extensions/theme-defaults/themes/dark_vs.json
extensions/theme-defaults/themes/light_modern.json
extensions/theme-defaults/themes/light_plus.json
extensions/theme-defaults/themes/light_vs.json
src/vs/editor/common/core/editorColorRegistry.ts
src/vs/editor/contrib/folding/browser/foldingDecorations.ts
src/vs/editor/contrib/parameterHints/browser/parameterHintsWidget.ts
src/vs/editor/contrib/suggest/browser/suggestWidget.ts
src/vs/editor/contrib/symbolIcons/browser/symbolIcons.ts
src/vs/editor/contrib/wordHighlighter/browser/highlightDecorations.ts
src/vs/platform/theme/common/colorUtils.ts
src/vs/platform/theme/common/colors/baseColors.ts
src/vs/platform/theme/common/colors/editorColors.ts
src/vs/platform/theme/common/colors/listColors.ts
src/vs/platform/theme/common/colors/miscColors.ts
src/vs/platform/theme/common/colors/quickpickColors.ts
src/vs/platform/theme/common/tokenClassificationRegistry.ts
src/vs/workbench/common/theme.ts
src/vs/workbench/contrib/debug/browser/callStackEditorContribution.ts
src/vs/workbench/contrib/scm/common/quickDiff.ts
src/vs/workbench/contrib/terminal/common/terminalColorRegistry.ts
"
for f in $files; do
    echo "old/$f $old/$f"
    echo "new/$f $new/$f"
done | xargs -n 2 -P 8 sh -c 'curl -fsS --create-dirs -o "$0/$1" "https://raw.githubusercontent.com/microsoft/vscode/$2" || echo "FAILED $1"' "$dir"
echo "old=$old new=$new dir=$dir"
diff -ru "$dir/old" "$dir/new"
```

- Any `FAILED` line makes the check incomplete. If a file moved, find its new location by searching the VS Code repo for `registerColor('<key>'`, and update the list above.
- No diff: nothing changed upstream. That doesn't show that this repo matches VS Code; only the full check below does. If there is a diff, ignore changes that aren't colors, and look up each changed key or scope in the tables below. A changed key that other keys refer to changes those too.
- When asked for a full check, or when a mapping is in doubt, also resolve every row of the tables from `$dir/new` and compare it with `tests/snapshots/{dark,light}.txt` (links are already resolved there; `theme.lua` has the link targets).

### 2. Resolve a UI color key

1. Look in `dark_modern.json` / `light_modern.json`, then follow `include`: Modern → Plus (`*_plus.json`) → VS (`*_vs.json`). The first file that sets the key wins. These files contain comments and trailing commas, so a strict JSON parser rejects them.
2. If none does, use the built-in default: `registerColor('<key>', …)` in the `.ts` files, the map in `terminalColorRegistry.ts` for `terminal.ansi*`, or `contributes.colors` in `extensions/git/package.json` for `gitDecoration.*`. Use its `dark` or `light` value, not `hcDark` / `hcLight`.
3. A default may name another key or a variable holding one: resolve that key from step 1. `transparent(c, x)` multiplies the alpha of `c` by `x`; `ifDefinedThenElse(k, a, b)` is `a` only if the theme files set `k`, else `b`; `oneOf(a, b, …)` is the first one that resolves to a color (skip `null`). Other helpers are in `src/vs/platform/theme/common/colorUtils.ts`.
4. Blend a color with alpha (`#RRGGBBAA`) per channel: `round(color * a + surface * (1 - a))`, with `a = AA / 255`. Round only the result: keep the alpha from `transparent()` as a fraction, or some colors come out one step off. The surface is `editor.background`, unless the table says otherwise.

Where a row names no fg, bg or sp, compare the one attribute the group sets to a color, or fg if it sets both.

| Groups | VS Code key |
|---|---|
| `Normal` fg / bg | `editor.foreground` / `editor.background` |
| `Cursor` bg | `editorCursor.foreground` |
| `CursorLine` | `editor.lineHighlightBorder` |
| `LineNr`, `CursorLineNr` | `editorLineNumber.foreground`, `editorLineNumber.activeForeground` |
| `Visual`, `VisualNOS` | `editor.selectionBackground`, `editor.inactiveSelectionBackground` |
| `IncSearch`, `Search` | `editor.findMatchBackground`, `editor.findMatchHighlightBackground` |
| `MatchParen` bg / sp | `editorBracketMatch.background` / `editorBracketMatch.border` |
| `NonText`, `Whitespace` | `editorWhitespace.foreground` |
| `Folded` | `editor.foldBackground` |
| `VertSplit` | `editorGroup.border` |
| `ErrorMsg`, `WarningMsg` | `errorForeground`, `editorWarning.foreground` |
| `WinBar` | `breadcrumb.foreground` |
| `DiffAdd`, `DiffChange` | `diffEditor.insertedLineBackground` |
| `DiffDelete` | `diffEditor.removedLineBackground` |
| `DiffText` | `diffEditor.insertedTextBackground`, blended onto `DiffAdd` |
| `NeogitDiffDeleteHighlight` bg | `diffEditor.removedTextBackground`, blended onto `DiffDelete` |
| `Pmenu` fg / bg | `editorSuggestWidget.foreground` / `.background` |
| `PmenuSel` fg / bg | `editorSuggestWidget.selectedForeground` / `.selectedBackground` |
| `TelescopeSelection`, `SnacksPickerListCursorLine` fg / bg | `quickInputList.focusForeground` / `.focusBackground` (links to `PmenuSel`; unlink them if the values ever differ) |
| `PmenuMatch`, `PmenuMatchSel` | `editorSuggestWidget.highlightForeground`, `.focusHighlightForeground` |
| `PmenuThumb`, `ScrollView` | `scrollbarSlider.background`, blended onto `Pmenu` bg and `editor.background` respectively |
| `NormalFloat` bg | `editorWidget.background` |
| `FloatBorder`, `TelescopePromptBorder` | `editorWidget.border`, blended onto `editorWidget.background` and `editor.background` respectively |
| `StatusLine` fg / bg | `statusBar.foreground` / `statusBar.background` |
| `MiniStatuslineDevinfo` bg | `statusBar.border` |
| `MiniStatuslineModeNormal` fg / bg | `statusBarItem.remoteForeground` / `.remoteBackground` |
| `TabLine` fg / bg | `tab.inactiveForeground` / `tab.inactiveBackground` |
| `TabLineSel` fg / bg | `tab.activeForeground` / `tab.activeBackground` |
| `TabLineFill` bg | `editorGroupHeader.tabsBackground` |
| `BufferLineIndicatorSelected` | `tab.activeBorderTop` |
| `NvimTreeNormal` fg / bg, `NvimTreeVertSplit` fg | `sideBar.foreground` / `sideBar.background`, `sideBar.border` |
| `NvimTreeCursorLine` | `list.hoverBackground` |
| `TelescopeMultiSelection` fg / bg | `list.activeSelectionForeground` / `list.activeSelectionBackground` |
| `GitSignsAdd`, `GitSignsChange`, `GitSignsDelete`, and the same `GitGutter*` groups | `editorGutter.addedBackground`, `.modifiedBackground`, `.deletedBackground` |
| `LuaLineDiffAdd`, `LuaLineDiffChange`, `LuaLineDiffDelete` | `gitDecoration.addedResourceForeground`, `.modifiedResourceForeground`, `.deletedResourceForeground` |
| `NvimTreeGitNew`, `…Renamed`, `…Staged`, `…Ignored`, `…Merge` | `gitDecoration.untrackedResourceForeground`, `.renamed…`, `.stageModified…`, `.ignored…`, `.conflicting…` |
| `IblIndent`, `IblScope` | `editorIndentGuide.background1`, `editorIndentGuide.activeBackground1` |
| `DiagnosticError`, `…Warn`, `…Info`, `…Hint` | `editorError.foreground`, `editorWarning.…`, `editorInfo.…`, `editorHint.…` |
| `LspReferenceText`, `LspReferenceWrite` | `editor.wordHighlightBackground`, `editor.wordHighlightStrongBackground` |
| `LspInlayHint` fg / bg | `editorInlayHint.foreground` / `editorInlayHint.background` |
| `LspCodeLens` | `editorCodeLens.foreground` |
| `LspSignatureActiveParameter` | `editorHoverWidget.highlightForeground` |
| `CmpItemMenu`, `CmpGhostText` | `descriptionForeground`, `editorGhostText.foreground` |
| `CmpItemKind*` | `symbolIcon.*Foreground` (`Enum` = `enumerator`, `EnumMember` = `enumeratorMember`); `Value` has no key and uses `editor.foreground`; plain `CmpItemKind` is a link to `Pmenu` |
| `RainbowDelimiterRed`, `…Yellow`, `…Blue` | `editorBracketHighlight.foreground1`, `2`, `3` |
| `debugPC` | `editor.stackFrameHighlightBackground` |
| `vim.g.terminal_color_0..15` (`utils.lua`) | `terminal.ansi*` |
| lualine `bg`, `bg2`, `fg`, `blue`, `accent_fg`, `inactive` | `statusBar.background`, `statusBar.border`, `statusBar.foreground`, `statusBarItem.remoteBackground`, `.remoteForeground`, `tab.inactiveForeground` |

Terminal and lualine colors aren't in the snapshots: compare them by reading `utils.lua` and `lua/lualine/themes/vscode.lua`.

Differences that are on purpose, not outdated colors:

- `ColorColumn` uses the `CursorLine` color, not `editorRuler.foreground`: VS Code draws a thin line, Neovim fills the whole column.
- Lualine's other mode colors have no VS Code counterpart.
- `@lsp.type.comment.c` and `@lsp.type.comment.cpp` are faded, not comment-colored: clangd reports inactive preprocessor regions as comments.
- `@lsp.type.keyword` has the `@keyword` color, not `keyword.control`: a server can report every keyword as this type, which would override Treesitter's distinction between `function` and `if`. `@lsp.typemod.keyword.controlFlow` has the `keyword.control` color.

### 3. Resolve a syntax color

Syntax colors are the `tokenColors` rules of the same `include` chain. A rule for `a.b` also matches `a.b.c`. The most specific matching scope wins, a parent selector (`source.css entity.name.tag`) adds specificity, and the including file wins ties. Text that no rule matches has `editor.foreground`. `tokenClassificationRegistry.ts` maps LSP semantic tokens to scopes, and `semanticTokenColors` in the theme files overrides a few. The `@lsp.*` groups have no rows, but are part of the full check: resolve the scope registered for their type (and modifier) and compare the color. If several scopes are registered, use the first one that a theme rule matches; if there are none but a supertype is named (`member` → `method`), use the supertype's. Skip types and modifiers that VS Code doesn't register.

| Groups | Scope |
|---|---|
| `@comment`, `@string`, `@number`, `@boolean` | `comment`, `string`, `constant.numeric`, `constant.language` |
| `@string.regexp`, `@string.escape` | `string.regexp`, `constant.character.escape` |
| `@keyword`, `@keyword.conditional`, `@operator` | `keyword`, `keyword.control`, `keyword.operator` |
| `@function`, `@type`, `@module` | `entity.name.function`, `entity.name.type`, `entity.name.namespace` |
| `@type.builtin`, `@type.builtin.c` | `support.type`, `storage.type` |
| `@variable`, `@constant`, `@label` | `variable`, `variable.other.constant`, `entity.name.label` |
| `@character.printf`, `@punctuation.special` | `constant.other.placeholder`, `punctuation.definition.template-expression.begin` |
| `@tag`, `@tag.attribute`, `@tag.delimiter` | `entity.name.tag`, `entity.other.attribute-name`, `punctuation.definition.tag` |
| `@tag.css`, `@type.css` | `source.css entity.name.tag.css`, `source.css entity.other.attribute-name.class.css` |
| `@property.css`, `@string.css` | `support.type.property-name.css`, `support.constant.property-value.css` |
| `@property.json`, `@property.yaml`, `@string.yaml` | `support.type.property-name.json`, `entity.name.tag.yaml`, `string.unquoted.plain.out.yaml` |
| `@string.html`, `@string.xml` | `string.quoted.double.html`, `string.quoted.double.xml` |
| `@markup.heading`, `@markup.strong`, `@markup.italic`, `@markup.raw` | `markup.heading`, `markup.bold`, `markup.italic`, `markup.inline.raw` |
| `@markup.list`, `@punctuation.special.markdown` | `punctuation.definition.list.begin.markdown`, `punctuation.definition.quote.begin.markdown` |
| `@diff.plus`, `@diff.minus`, `@diff.delta` | `markup.inserted`, `markup.deleted`, `markup.changed` |

The older per-language groups (from `-- Markdown` through `-- YAML` in `theme.lua`) should have the same color as the Treesitter group for the same kind of token. They aren't part of the full check; check them when asked, or when a syntax color changes. To see which text a group matches, read the syntax file that defines it: `$VIMRUNTIME/syntax/` or the language's syntax plugin (the `js*` groups are from pangloss/vim-javascript; most `typescript*` groups are in `$VIMRUNTIME/syntax/shared/typescriptcommon.vim`). For VS Code's scope of that text, read its grammar in `extensions/<language>/syntaxes/`, e.g. `extensions/typescript-basics/syntaxes/TypeScript.tmLanguage.json`. If a group covers several kinds of text, use the color of the most common kind; if none stands out, leave it and report it. Also check which other groups link to it: `typescriptLabel`, for example, colors object keys too, so it's the variable color on purpose.

### 4. Report and update

Start the report with one of these lines, so the outcome is clear at a glance:

- `✅ UP TO DATE: no differences with VS Code <short commit> (<date>)`
- `❌ DIFFERENCES FOUND: <number> groups differ from VS Code <short commit> (<date>)`
- `⚠️ INCOMPLETE: <what couldn't be checked>; <number> differences found so far`

Use `UP TO DATE` only after a full check in which every row was resolved and compared. An empty diff in step 1 alone is `INCOMPLETE`: say that nothing changed upstream, but the full check wasn't done. Differences listed above as on purpose don't count. If you fixed the differences, still start with `DIFFERENCES FOUND` and add `, all fixed` or `, <number> fixed`.

Below that line, report each difference (group, theme, key, current value, VS Code's value), anything you couldn't resolve, and what you didn't check. If asked only to check, change nothing but report. When fixing a color, follow the palette key rules under Architecture, update every group that plays the same role (and lualine, which has its own hex values), then regenerate the snapshots and read the diff. Update the last verified commit only when every difference in the full check is fixed or listed above as on purpose; open questions about the older per-language groups don't block it.

## Adding plugin support

1. Add a block with a section comment in `theme.set_highlights`, naming the VS Code color keys it mirrors.
2. Use existing palette keys, one `d_` and one `l_` per attribute. Prefer `link = "…"` over duplicating an existing group's attributes.
3. Regenerate both snapshots and read the diff.
4. Check the result in both backgrounds.
5. Add the plugin to the README's "Supported Plugins" list.
