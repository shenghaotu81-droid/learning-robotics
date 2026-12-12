# 旧项目与资料归档

[回到学习路线图](../README.md) · 2026-12-12 整理。这里保留过去的实现和调研，不需要先完成这些项目才能开始学习。

| 内容 | 适合回看什么 |
| --- | --- |
| [Exchange Sim](projects/exchange-sim/README.md) | 一分钟视觉兑换仿真、算法插件和[配对实验](projects/exchange-sim/docs/VALIDATION.md) |
| [拾页 / Ferry](projects/ferry/README.md) | 采集队列、离线检索、终端交互与测试 |
| [选题研究](docs/IDEAS.md) · [项目接续资料](docs/PROJECT_HISTORY.md) | 早期决策、验证范围、工具与历史版本 |

从仓库根目录按需运行，依赖见各项目说明。

```bash
python3 archive/run.py exchange
python3 archive/run.py exchange --headless --video
python3 archive/run.py ferry demo
make -C archive test
make -C archive build
```

也可以先进入 `archive/`，继续使用此前的 `python3 run.py` 和 `make` 命令。启动器将相对参数解析到对应项目。各项目的 `.local/` 包含本机数据和构建产物，不随 Git 分发。历史实验的来源记录保留运行时路径。

归档内容保留原有的 [MIT 许可与版权声明](LICENSE)。
