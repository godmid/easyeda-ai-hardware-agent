# 嘉立创 EDA CLI 能力探针

## 目的

在未选择项目语言、框架或脚手架之前，先验证嘉立创 EDA CLI/Skill 的真实能力边界。

本探针不代表项目已选定 Python、TypeScript 或其他技术栈。后续技术选型必须依据本文件中的实测结果。

## 探针环境

- 客户端：JLCEDA Pro
- 客户端版本：`4.1.128.eafc08c8`
- 构建号：`v41.2.1-jlc-sa-win-x64.6`
- CLI 发行版：`lceda-pro`
- CLI 可用：是
- 当前运行模式：`ONLINE`
- 本地 bridge：已连接
- bridge 与 CLI 版本：一致
- 当前用户会话：存在，探针未关闭或修改该会话

## 已验证能力

### 1. CLI 检测与运行时探针

已通过官方 EasyEDA CLI Skill 的检测脚本确认：

- 可定位 `lceda-pro` 可执行文件
- 可读取客户端版本和构建号
- CLI 可执行
- bridge 已连接
- CLI 与 bridge 版本一致
- 当前运行模式为 `ONLINE`

### 2. 工程创建与画布前置条件

已通过无界面 CLI 会话创建临时工程：

- 创建工程成功
- 打开工程成功
- 创建板子成功
- 取得原理图和 PCB UUID
- 打开 PCB 文档成功
- 等待 PCB 文档就绪成功
- 获取当前板子信息成功

临时工程已清理；探针结束后只保留用户原有会话。

### 3. DRC

已通过已打开的 PCB 文档执行详细 DRC：

```json
{
  "state": "passed",
  "totalCount": 0,
  "failedItems": 0,
  "violations": []
}
```

结论：当前版本支持通过 API 执行 DRC，并返回机器可读结果。

### 4. BOM

已通过 `PCB_ManufactureData.getBomFile` 生成 CSV BOM：

- 生成成功
- 文件名：`EDA_Loop_Probe_BOM.csv`
- 类型：`text/csv`
- 大小：326 字节
- 直接写入文件成功
- 内容按 UTF-16LE 解码，首行为制表符分隔的表头

结论：当前版本支持 BOM 生成和直接写入文件。

### 5. 网表

已通过 `PCB_ManufactureData.getNetlistFile` 生成嘉立创 EDA 专业版网表：

- 生成成功
- 文件名：`EDA_Loop_Probe_Netlist.enet`
- 大小：815 字节
- 直接写入文件成功

结论：当前版本支持网表生成和直接写入文件。

### 6. Gerber 制造文件

已通过 `PCB_ManufactureData.getGerberFile` 生成 Gerber ZIP：

- 生成成功
- 类型：`application/zip`
- 大小：4336 字节
- 直接写入文件成功
- ZIP 可正常解压

解压后包含：

- `Gerber_BoardOutlineLayer.GKO`
- `Gerber_BottomLayer.GBL`
- `Gerber_BottomSilkscreenLayer.GBS`
- `Gerber_BottomSilkscreenLayer.GBO`
- `Gerber_TopLayer.GTL`
- `Gerber_TopSolderMaskLayer.GTS`
- `Gerber_TopSilkscreenLayer.GTO`
- `FlyingProbeTesting.json`
- `PCB下单必读.txt`

结论：当前版本支持 Gerber 制造文件导出，生成物可验证。

### 7. 格式校验与失败处理

已使用无效源文件执行 `format validate`：

- 返回顶层 `ok:false`
- 返回稳定错误码：
  - `DOCHEAD_NOT_FIRST`
  - `HEAD_NOT_JSON`
- 返回文件行号、错误类型和修复提示

结论：当前版本可对生成的源文件进行结构化失败诊断。

### 8. 缺失工程路径

已使用不存在的 `.eprj3` 路径执行 `open`：

- CLI 返回了新的无界面会话
- 未返回明确的“工程不存在”错误
- 会话路径字段保留了指定路径

结论：不能仅根据 `open` 的顶层 `ok:true` 判断工程已打开；必须在后续步骤检查会话和工程状态。

## 已验证项

### `.eprj3` 本地保存与重新打开

已在用户明确授权后，通过 EDA 客户端设置界面将运行模式从 `ONLINE` 切到 `HALF_OFFLINE`，完成本地工程探针：

- 在受控工程根目录创建本地工程
- `createProject` 使用 `fileFormat='eprj3'`
- 工程目录中生成 `.eprj3` 文件和原理图、PCB、面板源文件
- 创建板子并保存到本地工程
- 关闭 CLI session
- 使用 `open --path <.eprj3>` 按完整路径重新打开
- 重新打开后读取到相同工程 UUID、工程名称、Board、原理图和 PCB
- 重新打开后的工程状态与创建前一致

本地工程文件在探针结束前已进行文件存在性、大小和 SHA-256 验证，随后删除临时工程目录。

结论：当前版本支持本地 `.eprj3` 工程的创建、保存、关闭和按路径重新打开。

### 运行模式切换机制

CLI 的 `mode switch` 有明确限制：

- `ONLINE` 不能通过 `mode switch` 切到 `HALF_OFFLINE`
- 尝试切换时返回 `MODE_SWITCH_LOCKED`
- `mode switch` 只允许在 `OFFLINE` 与 `HALF_OFFLINE` 之间切换

本探针通过 EDA 客户端设置界面完成：

```text
ONLINE → HALF_OFFLINE → 本地 .eprj3 探针 → ONLINE
```

应用设置后，CLI `mode query` 已返回 `HALF_OFFLINE`；探针结束后再次通过设置界面恢复为 `ONLINE`，并由 `mode query` 确认。

结论：自动化适配器不能假定 CLI 可从 `ONLINE` 切换模式；需要区分“CLI 可切换”和“GUI 可切换”，并在运行时明确记录当前模式。

## 技术选型影响

### 已确认适合的方向

- CLI/Skill 可通过受控命令调用
- API 文档可从本机客户端动态查询
- DRC、BOM、网表和 Gerber 可通过 API 生成
- 结果可保存为文件并进行哈希和类型验证
- 错误返回可映射为机器可读结构

### 不应提前锁定的内容

- 不应在本阶段锁定 Python 或 TypeScript
- 不应假定 CLI 内置导出命令；当前版本导出能力通过 `invoke` 和 API 完成
- 不应假定 `open` 成功即工程有效；必须检查工程状态
- 不应假定 CLI 可从 `ONLINE` 切换运行模式；该动作需要客户端设置界面

### 下一步技术选型依据

候选语言和框架应至少验证：

- 能否稳定封装 CLI 进程调用和超时
- 能否解析结构化 JSON 返回
- 能否保存命令、参数、版本、耗时和错误
- 能否实现固定测试和证据归档
- 能否跨平台运行并接入多模型 API
- 能否以最小依赖实现能力探针和测试

技术选型完成后，必须同步更新 `CODE_STYLE.md`、`README.md`、安装说明和测试命令。

## 结论

当前版本的嘉立创 EDA CLI 已具备可用于 MVP 的核心能力：

- 工程创建与画布操作
- DRC
- BOM
- 网表
- Gerber
- 结构化失败诊断
- 本地 `.eprj3` 创建、保存和重新打开

下一阶段可以依据已验证能力决定具体语言和脚手架，并开始实现最小 CLI 适配器与固定测试。
