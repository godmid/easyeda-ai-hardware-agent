# EDA-Loop-Agent

面向嘉立创 EDA AI 生态热身赛的 AI Agent 项目。

目标：从自然语言硬件需求生成可编辑的 `.eprj3` 工程，执行结构化校验，自动修订并输出可复现的设计证据。

## 项目文档

- [产品需求文档（PRD）](docs/PRD.md)
- [架构说明](docs/architecture.md)
- [嘉立创 EDA CLI 能力探针](docs/TECHNOLOGY-PROBE.md)
- [赛事规则与提交清单](docs/contest-rules.md)
- [Agent 协作规则](AGENTS.md)
- [贡献指南](CONTRIBUTING.md)
- [代码规范](CODE_STYLE.md)

其他 Agent 在开始工作前必须阅读 [AGENTS.md](AGENTS.md)。

## 当前阶段

- [x] 探针嘉立创 EDA CLI 能力
- [ ] 建立需求规格与设计计划格式
- [ ] 跑通最小 ESP32-C3 USB-C 电源板
- [ ] 加入锂电池充电与保护
- [ ] 实现增量改版和自动修订
- [ ] 完成多模型兼容性测试

## 首个验收目标

一块 USB-C 供电/充电的 ESP32-C3 传感器板：

- ESP32-C3
- USB-C 供电
- 锂电池充电与保护
- 3.3V 电源
- I2C 温湿度传感器
- LED 与按键
- 2 层 PCB
- 可制造、低成本

## 参赛话题

`#嘉立创EDA AI生态热身赛`
