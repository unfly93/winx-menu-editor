# Win+X Menu Editor

Customize the native Windows 11 **Win+X** menu (right-click the Start button)
with a compact, Visual-mode-friendly configuration layout.

![Win+X Menu Editor preview](https://raw.githubusercontent.com/unfly93/winx-menu-editor/main/preview.png)

## How it differs from Quick Link Menu

`Quick Link Menu` focuses on offering a built-in catalog of shortcuts while
keeping the stock Windows menu structure and order. **Win+X Menu Editor** is
designed as a free-form layout and custom command-line editor:

- **Full-menu reordering:** Freely reorder, hide, or insert separators anywhere
  across all native Win+X items and custom commands.
- **Arbitrary custom commands:** Launch any executable, `.msc`, `.cpl`, URI, or
  command with custom arguments, working directory, optional UAC elevation, and
  optional `&` access keys (e.g. launching Windows PowerShell inside Windows
  Terminal).
- **Native item renaming:** Override display labels of individual stock items
  while preserving their native access keys (or assigning a new one with `&`)
  and leaving unmodified items native.
- **Lossless stock restoration:** Reinsert deleted native items back into their
  original Windows 11 positions without removing or displacing custom commands.

## Features

- **Unified ordering (`menuOrder`).** Reorder native items, separators, and
  custom commands in one list using up/down arrows, or remove a row to hide it.
  Custom commands are matched directly by **Display name** (no slot numbers to
  cross-reference, and no fixed 10-slot cap).
- **Windows Terminal PowerShell presets.** Includes ready-to-enable
  **Windows PowerShell** and **Windows PowerShell (Admin)** presets targeting
  Windows Terminal's built-in profile GUID
  (`wt.exe -p "{61c54bbd-c2c6-5271-96e7-009a87ff44bf}"`) so they keep working
  even if the profile is renamed. Both are disabled by default to avoid
  duplicating the stock Terminal entries on a fresh Windows 11 install; enable
  either preset in **Custom commands** to show it right below Terminal (Admin).
- **Access key (`&`) support.** Renamed stock items automatically keep their
  native Win+X access keys unless overridden with `&`, and custom commands can
  define access keys by prefixing a letter with `&` (use `&&` for a literal `&`).
- **Automatic fallback & lossless stock restoration.**
  - Any enabled command in `customItems` omitted from `menuOrder` is
    automatically appended to the end of the menu so nothing is silently lost.
  - Enable **Restore removed stock items (keep custom items)**
    (`restoreMissingStockItems`) under **General settings** to automatically
    reinsert deleted native Win+X items at their original Windows 11 positions
    without removing or displacing your custom commands.
- **Native fidelity & safe restore.** Unmodified stock items reuse the original
  XAML elements (preserving native access keys, system display language, and
  dynamic *Update and shut down* items). When the menu closes, the original
  Win+X menu is restored cleanly.
- **Optional power submenu & stock renames.** Customize the *Shut down or sign
  out* submenu (including an optional *Lock* action) or rename specific stock
  items without cluttering the main layout.

## Installation & Usage

1. In [Windhawk](https://windhawk.net/), click **Create a new mod** (or open an
   existing mod for editing).
2. Paste the full contents of [Mod/winx-menu-editor.wh.cpp](Mod/winx-menu-editor.wh.cpp)
   and compile it.
3. Open the mod's **Settings** tab (if upgrading from an older layout, click
   **Reset to defaults** once).
4. Configure your commands under **Custom commands**, and use **Win+X menu
   order** to reorder, hide, or insert native items, separators, and **Custom
   command** rows (by entering the matching Display name). Changes take effect
   immediately without restarting Explorer.

## Compatibility

Requires Windows 11 (x64; ARM64 untested) with the standard XAML Win+X menu. Mods that replace the Windows 11 Win+X menu with the legacy Windows 10 Win32 menu, as well as **Quick Link Menu** (quick-link-menu), are incompatible (both hook FlyoutBase::ShowAt and rewrite the same Win+X menu). Compatible with Windhawk 1.7.3+ (uses `#! $showIf` / `#! $hideIf`
compatibility annotations that activate automatically on Windhawk 2.0+).

## Credits

- Based on `Quick_Link_Menu` from [CTravkin/DSN_Windhawk_Mods](https://github.com/CTravkin/DSN_Windhawk_Mods).
- Built for [Windhawk](https://windhawk.net/).
- Licensed under the [MIT License](LICENSE).
