# 贡献指南

感谢你对 Snapline 感兴趣！本项目使用 C# / .NET Framework 4.8+ 开发，欢迎提交 Issue、PR 或功能建议。

## 环境要求

- Windows 10 / 11
- .NET Framework 4.8 或更高版本（开发环境建议安装对应的 Visual Studio / Build Tools）
- PowerShell（用于运行仓库自带的构建脚本）

## 本地构建与运行

仓库根目录下提供了构建脚本，参考 README 中的说明执行：

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\windows\build.ps1
```

生成的文件位于 `windows/bin/` 目录。也可以直接用 Visual Studio 打开解决方案文件，选择 Debug/Release 配置后 `dotnet build`（如果项目已迁移为 SDK 风格）或直接在 IDE 中 F5 运行调试。

## 提交前自查清单

- [ ] 代码可以在本机正常编译通过（`dotnet build` 或 Visual Studio 编译无报错）；
- [ ] 核心功能（截图、暂存、重命名、图片转换、PDF 工具）手动验证未出现回归；
- [ ] 遵循现有代码风格（命名规范、文件组织方式参照当前代码库约定）；
- [ ] 变更有清晰的 commit message，说明改动动机；
- [ ] 如涉及用户可见行为变化，更新 README 或 CHANGELOG。

## 如何提交 Issue

- Bug 报告请使用仓库提供的 Bug Report 模板，尽量附上 Windows 版本、.NET 版本、重现步骤和 `diagnostics.log`（若有）；
- 功能建议请使用 Feature Request 模板，说明要解决的问题和期望的方案。

## 如何提交 Pull Request

1. Fork 本仓库并新建分支；
2. 完成改动并通过上面的自查清单；
3. 提交 PR 时请按照仓库的 PR 模板填写改动说明、改动类型和关联 Issue；
4. 等待维护者 review，根据反馈进行修改。
