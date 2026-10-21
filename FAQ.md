# 常见问题

本页结论来自对沙盒源代码的实际阅读，不依据界面文案或第三方描述。

**追溯方式**：每条结论末尾标注分析所依据的代码提交短号（点击可查看该提交）。后续复核时，只需查看该提交之后的改动是否触及结论中列出的代码位置；若被改动，结论需重新判定。

**当前分析基线**：[c3e59fdb](https://github.com/sandboxie-plus/Sandboxie/commit/c3e59fdb18d50199ebfccf7764e1d6c4e007de96)（上游 sandboxie-plus/Sandboxie `master`，2026-10-19，版本 1.18.8 / 5.73.8）

---

## 资源访问设置能设置封禁沙盒内的目录吗？

**结论：不能。** 资源访问设置里的 File/Folder 规则只描述宿主路径；路径一旦落在沙盒自己的目录 `C:\Sandbox\<用户>\<盒子>\...` 之内，驱动会判定为 boxed path 并跳过整张规则表，写进去的规则被静默忽略 —— 不生效，也不报错。

**原因**

1. 资源访问面板的 File 类型只有 `Normal / Open / Open for All / Closed / Read Only / Box Only (Write Only)`，分别落成 `NormalFilePath / OpenFilePath / OpenPipePath / ClosedFilePath / ReadFilePath / WriteFilePath`（`SandboxiePlus/SandMan/Windows/OptionsAccess.cpp:606`、`:446`）。这些项都是为「访问沙盒外的宿主位置」设计的：`Closed` 的说明是 “Deny access to host location and prevent creation of sandboxed copies”（`:345`），`Box Only` 是 “Hide host files, folders or registry keys from sandboxed processes”（`:348`）。
2. 面板显示的路径是宏展开后的宿主路径：`ExpandPath()` 走 `theAPI->Nt2DosPath(pBox->Expand(sPath))`（`:393`），`CSandBox::Expand()` 支持 `%BoxPath% / %BoxName% / %SbieHome%` 等宏（`SandboxiePlus/QSbieAPI/Sandboxie/SandBox.cpp:326`）。因此语法上可以填 `%BoxPath%\drive\C\xxx\`，展开后即 `C:\Sandbox\<用户>\<盒子>\drive\C\xxx\`。
3. 驱动判定顺序（`Sandboxie/core/drv/file.c`）：`:1260` 用 `Box_IsBoxedPath()` 判定本次打开是否落在本盒目录内（`Sandboxie/core/drv/box.c:582` 为纯前缀比较）；`:1320` 的 `if (! IsBoxedPath)` 之内才执行 Open/Closed/Read/Write 规则匹配；`:1647` 的 `else` 分支（沙盒内路径）中原有的访问检查已被整段注释掉，不做任何规则判定。即沙盒内目录的访问在规则引擎中没有判定入口。

**可以做到的封禁**

- 写宿主真实路径 + `Closed`，可按程序前缀细分：`prog.exe,C:\Data\` 或 `!prog.exe,C:\Data\`。`Closed` 会连带阻止沙盒为该路径创建副本，对沙盒内程序即等效封禁，且对安装在沙盒内的程序同样生效。
- `Read Only`（只读）、`Box Only`（沙盒程序看不到宿主原件）为同一套宿主路径语义，同样可用。

**做不到的**

- 封禁已存在于盒子存储内的副本：程序硬编码 `C:\Sandbox\<用户>\<盒子>\...` 时会被当作 boxed path 放行，规则拦不住。
- 用 NTFS 拒绝 ACL 硬限制该子目录不推荐作为安全边界：盒子目录 DACL 由 Sandboxie 自行管理（1.18.8 为 `KmdUtil` 增加了 `fixboxdacls`），且修改属性、删除等操作经 SbieSvc 以 SYSTEM 代理执行。
- 更干净的做法：先用 `Closed` 从源头阻止副本生成，再删除已生成的副本。

**结论依据**：提交 [c3e59fdb](https://github.com/sandboxie-plus/Sandboxie/commit/c3e59fdb18d50199ebfccf7764e1d6c4e007de96)

- `SandboxiePlus/SandMan/Windows/OptionsAccess.cpp:345`、`:348`、`:393`、`:446`、`:606`
- `SandboxiePlus/QSbieAPI/Sandboxie/SandBox.cpp:326`
- `Sandboxie/core/drv/file.c:1260`、`:1320`、`:1647`
- `Sandboxie/core/drv/box.c:582`

*分析日期：2026-10-21*
