---
name: manage-user-data
description: Use when inspecting, cleaning, zipping or restoring a Godot 4 project's user:// folder (saves, caches, logs, test data) in a project that has the Manage User Data editor plugin (addons/manage_user_data), or when scripting those operations headless with its UserDataOps helpers.
---

# Manage User Data

An **editor-only** Godot 4.3+ plugin. A **User Data** toolbar button opens a dialog that lists
`user://` as a checkbox tree with sizes, search, type filters, preview, sort, auto-refresh,
Zip Selected / Restore Zip, selective delete, and an opt-in **Clean on Play** that deletes chosen
items every time you press Play. Nothing in it runs in an exported game.

All decision logic lives in `user_data_ops.gd` (no editor API, no `class_name`), so an agent can
call it headless. `plugin.gd` is only the dialog.

## Install and enable

1. Copy `addons/manage_user_data/` (`plugin.cfg`, `plugin.gd`, `user_data_ops.gd`) into the project.
2. Enable **Manage User Data** in Project Settings > Plugins
   (`[editor_plugins] enabled=PackedStringArray("res://addons/manage_user_data/plugin.cfg")`).

## Common tasks

Load the helpers with `preload` (they are all `static`):

```gdscript
const Ops := preload("res://addons/manage_user_data/user_data_ops.gd")
```

### 1. Wipe test data or caches from a script

```gdscript
var targets: Array[String] = Ops.clean_targets(PackedStringArray(["test_runner/", "*.tmp"]))
print(Ops.describe(targets))              # {files, folders, bytes}
var result := Ops.delete_paths(targets)   # {"deleted": int, "failed": Array[String]}
```

`Ops.clean_on_play(patterns)` does `delete_paths(clean_targets(patterns))` in one call.
`Ops.invalid_patterns(patterns)` lists patterns that will be ignored.

### 2. Delete specific paths safely

```gdscript
var paths: Array[String] = ["user://saves/slot_0/progress.json", "user://cache"]
var result := Ops.delete_paths(paths)
if not result.failed.is_empty():
    push_warning("Could not delete: %s" % str(result.failed))
```

`delete_paths` removes deepest first, refuses anything outside `user://` (`Ops.is_safe_target`),
and removes symlinks as links. Prefer it over hand-written `DirAccess.remove_absolute` loops.

### 3. Turn on Clean on Play

In the dialog: tick **Clean on Play** under the tree and enter comma-separated patterns
(default `test_runner/`). It is stored in editor project metadata (section `manage_user_data`,
keys `clean_on_play_enabled` and `clean_on_play_patterns`), not in `project.godot`. Pattern rules:

| Pattern | Matches |
|---|---|
| `test_runner` | that file or folder |
| `test_runner/` | that folder only |
| `*.tmp` | names ending `.tmp` directly in `user://` (no recursion) |
| `saves/*.bak` | the same inside one folder |

Wildcards work in the last segment only. Absolute paths, `:`, `\`, `..` and all-wildcard
top-level patterns (`*`, `*.*`, `.*`) are refused.

### 4. Zip user data for a bug report, then restore it

```gdscript
var zip := "user://" + Ops.default_zip_name(ProjectSettings.get_setting("application/config/name"))
var paths: Array[String] = ["user://saves"]
var r := Ops.zip_paths(paths, zip)        # {"error": Error, "files": int, "skipped": Array[String]}

var listing := Ops.zip_listing(zip)       # {error, entries, existing, unsafe}; writes nothing
var restored := Ops.unzip_into_user(zip)  # {"error": Error, "files": int, "skipped": Array[String]}
```

Zip entries are relative to `user://`. Restore skips entries that would land outside `user://`.

### 5. Read a file without changing it

```gdscript
var p := Ops.preview("user://saves/progress.json")   # max_bytes defaults to 65536
print(p.kind, "\n", p.text)   # kind: json, text, binary, image, folder, missing, refused
```

### 6. Sizes and labels

```gdscript
Ops.calculate_folder_size("user://saves")   # bytes, never follows symlinks
Ops.format_file_size(1572864)                # "1.50 MB"
Ops.get_file_type_label("save.json.bak")     # "Backup"
```

### 7. Add a new type filter (contributing to the addon)

Add a `FILTER_*` constant and a `FILTER_LABELS` entry in `user_data_ops.gd` (the menu is built
from it), a `match` arm in `matches_type`, and tests in `tests/test_filter_logic.gd`. If the filter
should match folders on its own, add it to `folder_can_match` in `filter_tree`.

## Verify headless

The repo's suites are `extends SceneTree` scripts that call the real ops code against real files:

```bash
godot --headless --editor --quit; godot --headless --path . --import
GODOT_BIN=godot bash tests/run_all.sh        # must end "0 failure(s)"
godot --headless --path . --script res://tests/test_clean_on_play.gd   # one suite
```

For your own checks, write the same kind of script: create files under a scratch folder in
`user://`, call `Ops`, assert with `FileAccess.file_exists`, then `quit(0 or 1)`.

## Gotchas

- Deletion is permanent. Only rows that are checked **and** visible are deleted from the dialog;
  a folder goes whole only if everything inside it is checked and visible.
- **Refresh** (the ⟳ icon) re-checks every row; Delete and Auto-refresh keep your checks.
- Clean on Play runs unattended on every Play: keep patterns narrow and check the match count
  shown next to the field.
- `user_data_ops.gd` has no `class_name`; always `preload` it. Do not add a `class_name`.
- The addon must stay Godot 4.3 compatible: no typed dictionaries or other 4.4+ syntax in `addons/`.
- `plugin.gd` methods such as `delete_selected_items()` work on the open dialog's tree; for
  scripted work use the `Ops` functions instead.
- This plugin inspects `user://`; it does not write saves. lrd_save's `.bak`, `.tmp`,
  `.v<N>.bak` files and lrd_run_log's `test_runner/` and `.jsonl` files are recognised by the
  filters but neither addon is required.
