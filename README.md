# Win+X Menu Editor

一个基于系统原版 Windows 11 **Win+X** 菜单（右键“开始”按钮）的 Windhawk Mod，将**菜单顺序**与**自定义程序详情**解耦，在 Windhawk Visual mode 下即可通过紧凑的单行下拉列表直观拖拽排序。

## 主要特性

- **紧凑单行排序列表（`menuOrder`）**：每行仅占一行高度，直接上下移动调顺序、删除即隐藏；支持全部 18 个原生 Win+X 项、分隔线以及 `custom1`~`custom10` 自定义槽位（Advanced JSON 亦支持 `custom:名称`）。
- **开箱即用**：默认预置完整的 Windows 11 原生 Win+X 顺序，并在“终端 / 终端 (管理员)”下方默认排入通过 Windows 终端（`wt.exe -p "Windows PowerShell"`）打开的 **Windows PowerShell** 与 **Windows PowerShell (管理员)**。
- **防漏配兜底与无损恢复原生项**：
  - 在 `customItems` 中启用但忘记加入 `menuOrder` 的自定义程序会自动追加到菜单末尾显示。
  - 在 `常规设置` 中开启 `恢复被删除的原生菜单项（保留自定义项）`（`restoreMissingStockItems`）后，已删除的系统原生项会自动按 Win11 原版相对位置插回，不会覆盖或打乱已有自定义项的位置。
- **原生体验与无损还原**：未改名的原生项直接复用系统 XAML 节点，保留快捷键、多语言与“更新并关机”等动态项；关闭菜单后自动无损还原。
- **兼容 Windhawk 1.7.3 与 2.0+**：使用 `#! $showIf` / `#! $hideIf` 条件显示注解，在 1.7.3 下安全兼容，升级 2.0+ 后自动按条件折叠无关字段。

## 文件位置

- 单文件独立 Mod 源码：[winx-menu-editor.wh.cpp](Mod/winx-menu-editor.wh.cpp)

## 使用方式

1. 在 Windhawk 中新建或编辑 Mod，粘贴 [winx-menu-editor.wh.cpp](Mod/winx-menu-editor.wh.cpp) 的全部内容并编译。
2. 如之前使用过旧版本配置，请在 Mod 的 **Settings（设置）** 页面点击 **Reset to defaults** 加载最新默认结构。
3. 在 `Win+X 菜单显示与顺序` 中上下排序或增删项，在 `自定义程序列表` 中管理自定义命令，保存后即时生效。

## Credits / 致谢

- Based on / 改造自 [CTravkin/DSN_Windhawk_Mods](https://github.com/CTravkin/DSN_Windhawk_Mods) (`Quick_Link_Menu`).
- Built for [Windhawk](https://windhawk.net/).