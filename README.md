# Win+X Menu Editor

Customize the native Windows 11 **Win+X** menu (right-click the Start button)
with a compact, Visual-mode-friendly configuration layout.

![Win+X Menu Editor preview](https://raw.githubusercontent.com/unfly93/winx-menu-editor/main/preview.png)

## How it differs from Quick Link Menu

`Quick Link Menu` focuses on offering a built-in catalog of shortcuts while
keeping the stock Windows menu structure and order. **Win+X Menu Editor** is
designed as a free-form layout and custom command-line editor:

- **Full-menu reordering:** Freely reorder, hide, or insert separators anywhere
  across all native Win+X items and custom slots.
- **Arbitrary custom commands:** Launch any executable, `.msc`, `.cpl`, URI, or
  command with custom arguments, working directory, and optional UAC elevation
  (e.g. launching Windows PowerShell inside Windows Terminal).
- **Native item renaming:** Override display labels of individual stock items
  while leaving unmodified ones native.
- **Lossless stock restoration:** Reinsert deleted native items back into their
  original Windows 11 positions without removing or displacing custom commands.

## Features

- **Compact single-line ordering (`menuOrder`).** Each row in Windhawk's Visual
  mode is a single compact dropdown. Reorder with up/down arrows, remove a row
  to hide it, or add `separator` and `custom1`..`custom10` slots anywhere.
- **Ready out of the box.** Ships with the complete native Windows 11 Win+X
  menu order plus **Windows PowerShell** and **Windows PowerShell (Admin)**
  launched inside **Windows Terminal** (`wt.exe -p "Windows PowerShell"`) right
  below Terminal / Terminal (Admin).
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
4. Use **Win+X menu order** to reorder, hide, or add native items, separators,
   and `custom1`..`custom10` slots, and configure your commands under **Custom
   commands**. Changes take effect immediately without restarting Explorer.

## Compatibility

Requires Windows 11 (x64; ARM64 untested) with the standard XAML Win+X menu. Mods that replace the Windows 11 Win+X menu with the legacy Windows 10 Win32 menu, as well as **Quick Link Menu** (quick-link-menu), are incompatible (both hook FlyoutBase::ShowAt and rewrite the same Win+X menu). Compatible with Windhawk 1.7.3+ (uses `#! $showIf` / `#! $hideIf`
compatibility annotations that activate automatically on Windhawk 2.0+).

## Credits

- Based on `Quick_Link_Menu` from [CTravkin/DSN_Windhawk_Mods](https://github.com/CTravkin/DSN_Windhawk_Mods).
- Built for [Windhawk](https://windhawk.net/).
- Licensed under the [MIT License](LICENSE).
