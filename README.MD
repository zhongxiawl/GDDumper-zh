# GDDumper 中文版（GDDumper-zh）

> 本项目是 [palepine/GDDumper](https://github.com/palepine/GDDumper) 的**非官方中文汉化版**，在保留上游全部功能与逻辑的前提下，将 Cheat Engine 界面菜单、地址列表条目、内置模板注释及常用报错提示翻译为中文。
>
> 上游仓库：<https://github.com/palepine/GDDumper>　·　许可证：GNU GPLv3（见 [LICENSE](LICENSE)）

Cheat Engine Godot Dumper 是一个基于 [Cheat Engine](https://github.com/cheat-engine/cheat-engine) API 的脚本，用于在运行时检查并导出 Godot 应用内部数据，可用于逆向分析、模组修改与调试。脚本支持转储 SceneTree 数据、根节点结构解析、符号列表更新等。

**本脚本仅供学习与研究用途，请遵守相关法律法规与游戏条款，理性使用。**

## 功能

- 支持 Godot 3.x / 4.x
- 自动解析偏移（offset）
- 支持 x64 / x32
- 将节点转储到 Cheat Engine 地址列表
- 根节点结构解剖
- 更新节点符号列表
- 基础 GD → CE 接口（API 见 [docs/GDUMPER_API.MD](docs/GDUMPER_API.MD)）
- 基于结构的 GDScriptFunction 反汇编器
- 任意 GDFunction 调用（实验性）
- 任意 GDScript / ScriptInstance 热重载（实验性）

## 运行条件

- 仅适用于使用 **GDScript** 的 Godot 程序（C# 程序支持有限）。
- 主要面向 `x64`；`x32` 在提供偏移的情况下一般可用。
- 建议 Cheat Engine **7.7 或更高版本**。

脚本正常工作通常需要：① 为根视图注册一个 CE 符号；② Godot 引擎版本与特性标记；③ 内部结构偏移。查找方法见上游 [docs/GUIDE.MD](docs/GUIDE.MD)。

## 安装

1. 安装 [Cheat Engine](https://github.com/cheat-engine/cheat-engine)。
2. 将本仓库中的 `autorun` 文件夹整体复制并合并到 **Cheat Engine 安装根目录**（与 CE 主程序同级）。
   - 最终路径应类似：`Cheat Engine 7.x\autorun\GDumper.lua`
3. **完全重启 Cheat Engine**（`autorun` 脚本仅在启动时加载）。
4. 在 CE 中附加到一个 Godot 游戏进程，检测到 Godot 后菜单栏会出现 `GDDumper` 菜单。

## 使用

1. 启动 CE 并附加到目标 Godot 程序。
2. 顶部菜单栏出现 `GDDumper` 后，可点击：
   - **解剖根节点**：解析根节点结构
   - **GD 结构解剖**：切换 GD 结构解剖
   - **添加模板**：向地址列表添加示例转储脚本模板
   - **调试模式**：开关调试输出
   - **附加脚本**：把 Dumper 脚本附加到当前表
   - **使用内置偏移**：开关是否使用内置偏移
   - **API 文档**：打开上游 API 文档
   - **支持作者**：打赏上游作者
3. 更多接口用法见 [docs/GDUMPER_API.MD](docs/GDUMPER_API.MD)。

## 汉化范围

- **CE 主菜单**：解剖根节点 / GD 结构解剖 / 添加模板 / 调试模式 / 附加脚本 / 使用内置偏移 / API 文档 / 支持作者
- **地址列表条目名**：转储器、模板：转储节点、转储全部节点（不含子节点）、常量、节点 / 对象 等
- **内置模板脚本注释**：点击「添加模板」后，脚本编辑器中可见的版本 / 偏移配置说明
- **常用弹窗与报错**：版本过旧、偏移未定义、视口指针无效、未找到节点 / 主节点、内置偏移缺失等

## 保留英文的部分

- 顶层菜单名 `GDDumper` 为品牌标识，保留英文；菜单查找与销毁逻辑按该名称匹配。
- 代码内部用作查找键的条目名（如 `DUMPED:`）、类型名（`INT` / `STRING` / `OBJECT` 等）保持英文，改动会导致功能失效。
- 底层 API 与调试控制台（`sendDebugMessage`）信息保留英文，便于排障与对照上游。
- `docs` 下的技术文档仍为英文上游原文。

## 目录结构

```
autorun/
├── GDumper.lua                  # 主脚本
├── gdform/GDForm.FRM            # 备用窗体（当前菜单未调用）
└── GDDumperModules/             # 功能模块
    ├── GDCommon.lua
    ├── GDFunctionStructDisassembler.lua
    ├── GDHardOffsets.lua
    ├── GDNodeMonitor.lua
    ├── GDSignatures.lua
    ├── GDStructWalker.lua
    ├── GDTypes.lua
    └── GDVersioning.lua
docs/                             # 上游英文文档与接口定义
```

## 说明与限制

- `autorun/gdform/GDForm.FRM` 为编码后的备用窗体，当前菜单并未调用，其内控件文案未改动。
- 本汉化版未在真机 CE 上逐一跑通；如遇菜单不显示，请先确认：已完全重启 CE、`autorun` 目录放置正确、已附加 Godot 进程，并留意 CE 是否弹出 Lua 报错。
- 上游不支持的引擎版本、问题反馈，请前往上游 [Issues](https://github.com/palepine/GDDumper/issues) 提交。

## 免责声明

本项目仅用于学习、研究与互操作性分析。使用者须自行承担使用风险，并确保其行为符合所在地法律法规及相关服务条款。
