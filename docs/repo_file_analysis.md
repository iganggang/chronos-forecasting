# Chronos Forecasting 仓库逐文件用途分析

> 说明：本文按 `git ls-files` 的全部受版本控制文件逐一说明用途；对于二进制权重、Notebook、结果 CSV 等文件，给出其在工程流程中的功能定位。

## 1) 仓库与协作元数据

| 文件 | 用途 |
|---|---|
| `.gitattributes` | 定义 Git 属性（如文本规范化/LFS 行为等）的占位配置，确保跨平台提交一致性。 |
| `.gitignore` | 定义应忽略的临时文件、构建产物、缓存、环境文件，保持仓库整洁。 |
| `LICENSE` | Apache-2.0 许可证全文，规定代码可用范围与责任边界。 |
| `NOTICE` | 法律声明补充文件。 |
| `CODE_OF_CONDUCT.md` | 社区行为准则。 |
| `CONTRIBUTING.md` | 贡献指南（开发流程、问题反馈、安全披露方式等）。 |
| `CITATION.cff` | 学术引用元信息，便于论文/工具自动生成引用。 |
| `README.md` | 项目主说明：模型家族、安装方式、推理示例、论文与链接。 |
| `pyproject.toml` | Python 包构建与依赖配置（项目元数据、可选依赖、打包入口）。 |

## 2) GitHub 维护与自动化

| 文件 | 用途 |
|---|---|
| `.github/ISSUE_TEMPLATE/bug_report.md` | Bug 报告模板，约束用户提交问题时的信息结构。 |
| `.github/ISSUE_TEMPLATE/config.yml` | Issue 模板全局配置（例如链接/模板开关）。 |
| `.github/workflows/ci.yml` | 持续集成工作流（测试、质量检查）。 |
| `.github/workflows/eval-model.yml` | 模型评估相关自动化工作流。 |
| `.github/workflows/publish-to-pypi.yml` | 发布到 PyPI 的自动化流程。 |

## 3) 核心 Python 包（`src/chronos`）

| 文件 | 用途 |
|---|---|
| `src/chronos/__about__.py` | 版本号等轻量元数据。 |
| `src/chronos/__init__.py` | 对外 API 导出层，统一暴露 Pipeline / Config / 关键类。 |
| `src/chronos/base.py` | 抽象基类与通用推理基础设施（输入校验、公共接口约束）。 |
| `src/chronos/utils.py` | 通用工具函数（张量/数值处理、辅助计算、共用逻辑）。 |
| `src/chronos/df_utils.py` | DataFrame 相关转换工具：把表格格式时序数据转为模型可消费格式。 |
| `src/chronos/boto_utils.py` | AWS/Boto 相关工具（如与云端存储或会话集成）。 |
| `src/chronos/chronos.py` | 第一代 Chronos（T5/GPT2 风格）推理主实现。 |
| `src/chronos/chronos_bolt.py` | Chronos-Bolt 推理实现（patch-based、高效直接多步分位数预测）。 |
| `src/chronos/chronos2/__init__.py` | Chronos-2 子包对外导出。 |
| `src/chronos/chronos2/config.py` | Chronos-2 结构与任务配置定义。 |
| `src/chronos/chronos2/layers.py` | Chronos-2 自定义网络层与模块化组件。 |
| `src/chronos/chronos2/model.py` | Chronos-2 模型主体（前向逻辑、参数化结构）。 |
| `src/chronos/chronos2/dataset.py` | Chronos-2 训练/推理数据集构建、样本切片与批处理相关逻辑。 |
| `src/chronos/chronos2/pipeline.py` | Chronos-2 高层 Pipeline（`from_pretrained`、`predict_df` 等用户入口）。 |
| `src/chronos/chronos2/trainer.py` | Chronos-2 训练器/训练循环封装。 |

## 4) 训练与评估脚本

| 文件 | 用途 |
|---|---|
| `scripts/README.md` | 脚本目录说明：如何训练、评估、复现实验与配置组织方式。 |
| `scripts/kernel-synth.py` | 合成数据/核函数相关数据生成脚本（用于训练数据扩充或实验）。 |
| `scripts/training/train.py` | 训练主入口脚本（读取配置、启动训练、保存 checkpoint）。 |
| `scripts/training/configs/chronos-gpt2.yaml` | GPT2 版本 Chronos 训练配置样例。 |
| `scripts/training/configs/chronos-t5-tiny.yaml` | Chronos T5 tiny 训练配置。 |
| `scripts/training/configs/chronos-t5-mini.yaml` | Chronos T5 mini 训练配置。 |
| `scripts/training/configs/chronos-t5-small.yaml` | Chronos T5 small 训练配置。 |
| `scripts/training/configs/chronos-t5-base.yaml` | Chronos T5 base 训练配置。 |
| `scripts/training/configs/chronos-t5-large.yaml` | Chronos T5 large 训练配置。 |
| `scripts/evaluation/evaluate.py` | 评估主入口：运行基准、计算指标、生成结果表。 |
| `scripts/evaluation/agg-relative-score.py` | 聚合相对分数计算脚本（多模型/多数据集对比汇总）。 |
| `scripts/evaluation/configs/in-domain.yaml` | 域内评估配置。 |
| `scripts/evaluation/configs/zero-shot.yaml` | 零样本评估配置。 |
| `ci/evaluate/backtest_config.yaml` | CI 场景回测配置（用于自动回归检查/基准一致性）。 |

## 5) 评估结果产物（CSV）

> 这些文件是实验结果快照，常用于 README/报告引用或回归对比，不是核心执行代码。

| 文件 | 用途 |
|---|---|
| `scripts/evaluation/results/chronos-bolt-base-in-domain.csv` | Chronos-Bolt base 域内评估明细结果。 |
| `scripts/evaluation/results/chronos-bolt-base-zero-shot.csv` | Chronos-Bolt base 零样本评估明细结果。 |
| `scripts/evaluation/results/chronos-bolt-base-agg-rel-scores.csv` | Chronos-Bolt base 聚合相对分数结果。 |
| `scripts/evaluation/results/chronos-bolt-small-in-domain.csv` | Chronos-Bolt small 域内评估明细结果。 |
| `scripts/evaluation/results/chronos-bolt-small-zero-shot.csv` | Chronos-Bolt small 零样本评估明细结果。 |
| `scripts/evaluation/results/chronos-bolt-small-agg-rel-scores.csv` | Chronos-Bolt small 聚合相对分数结果。 |
| `scripts/evaluation/results/chronos-bolt-mini-in-domain.csv` | Chronos-Bolt mini 域内评估明细结果。 |
| `scripts/evaluation/results/chronos-bolt-mini-zero-shot.csv` | Chronos-Bolt mini 零样本评估明细结果。 |
| `scripts/evaluation/results/chronos-bolt-mini-agg-rel-scores.csv` | Chronos-Bolt mini 聚合相对分数结果。 |
| `scripts/evaluation/results/chronos-bolt-tiny-in-domain.csv` | Chronos-Bolt tiny 域内评估明细结果。 |
| `scripts/evaluation/results/chronos-bolt-tiny-zero-shot.csv` | Chronos-Bolt tiny 零样本评估明细结果。 |
| `scripts/evaluation/results/chronos-bolt-tiny-agg-rel-scores.csv` | Chronos-Bolt tiny 聚合相对分数结果。 |
| `scripts/evaluation/results/chronos-t5-base-in-domain.csv` | Chronos T5 base 域内评估明细结果。 |
| `scripts/evaluation/results/chronos-t5-base-zero-shot.csv` | Chronos T5 base 零样本评估明细结果。 |
| `scripts/evaluation/results/chronos-t5-base-agg-rel-scores.csv` | Chronos T5 base 聚合相对分数结果。 |
| `scripts/evaluation/results/chronos-t5-small-in-domain.csv` | Chronos T5 small 域内评估明细结果。 |
| `scripts/evaluation/results/chronos-t5-small-zero-shot.csv` | Chronos T5 small 零样本评估明细结果。 |
| `scripts/evaluation/results/chronos-t5-small-agg-rel-scores.csv` | Chronos T5 small 聚合相对分数结果。 |
| `scripts/evaluation/results/chronos-t5-mini-in-domain.csv` | Chronos T5 mini 域内评估明细结果。 |
| `scripts/evaluation/results/chronos-t5-mini-zero-shot.csv` | Chronos T5 mini 零样本评估明细结果。 |
| `scripts/evaluation/results/chronos-t5-mini-agg-rel-scores.csv` | Chronos T5 mini 聚合相对分数结果。 |
| `scripts/evaluation/results/chronos-t5-tiny-in-domain.csv` | Chronos T5 tiny 域内评估明细结果。 |
| `scripts/evaluation/results/chronos-t5-tiny-zero-shot.csv` | Chronos T5 tiny 零样本评估明细结果。 |
| `scripts/evaluation/results/chronos-t5-tiny-agg-rel-scores.csv` | Chronos T5 tiny 聚合相对分数结果。 |
| `scripts/evaluation/results/chronos-t5-large-in-domain.csv` | Chronos T5 large 域内评估明细结果。 |
| `scripts/evaluation/results/chronos-t5-large-zero-shot.csv` | Chronos T5 large 零样本评估明细结果。 |
| `scripts/evaluation/results/chronos-t5-large-agg-rel-scores.csv` | Chronos T5 large 聚合相对分数结果。 |
| `scripts/evaluation/results/seasonal-naive-in-domain.csv` | Seasonal Naive 基线模型域内结果。 |
| `scripts/evaluation/results/seasonal-naive-zero-shot.csv` | Seasonal Naive 基线模型零样本结果。 |

## 6) Notebook 示例

| 文件 | 用途 |
|---|---|
| `notebooks/chronos-2-quickstart.ipynb` | Chronos-2 快速上手示例，演示预测流程。 |
| `notebooks/deploy-chronos-to-amazon-sagemaker.ipynb` | 在 Amazon SageMaker 上部署 Chronos-2 的实践教程。 |

## 7) 测试代码与测试模型夹具（fixtures）

| 文件 | 用途 |
|---|---|
| `test/__init__.py` | 测试包初始化。 |
| `test/util.py` | 测试工具函数（构造输入、辅助断言、公共 fixture）。 |
| `test/test_utils.py` | `src/chronos/utils.py` 相关单测。 |
| `test/test_df_utils.py` | `src/chronos/df_utils.py` 相关单测。 |
| `test/test_chronos.py` | 第一代 Chronos 推理功能与边界行为测试。 |
| `test/test_chronos_bolt.py` | Chronos-Bolt 功能测试。 |
| `test/test_chronos2.py` | Chronos-2 管道、数据处理与预测行为测试。 |
| `test/dummy-chronos-model/config.json` | 第一代 Chronos 假模型配置（测试专用）。 |
| `test/dummy-chronos-model/generation_config.json` | 第一代 Chronos 生成参数配置（测试专用）。 |
| `test/dummy-chronos-model/pytorch_model.bin` | 第一代 Chronos 假模型权重（测试专用）。 |
| `test/dummy-chronos-bolt-model/config.json` | Chronos-Bolt 假模型配置（测试专用）。 |
| `test/dummy-chronos-bolt-model/model.safetensors` | Chronos-Bolt 假模型权重（测试专用）。 |
| `test/dummy-chronos2-model/config.json` | Chronos-2 假模型配置（测试专用）。 |
| `test/dummy-chronos2-model/model.safetensors` | Chronos-2 假模型权重（测试专用）。 |
| `test/dummy-chronos2-lora/adapter_config.json` | Chronos-2 LoRA 适配器配置（测试专用）。 |
| `test/dummy-chronos2-lora/adapter_model.safetensors` | Chronos-2 LoRA 适配器权重（测试专用）。 |

## 8) 结构化解读（按职责）

- **产品入口层**：`README.md` + `src/chronos/__init__.py` + 各 pipeline 文件，定义“用户如何用”。
- **模型实现层**：`chronos.py` / `chronos_bolt.py` / `chronos2/*.py`，定义“模型如何算”。
- **数据与接口层**：`df_utils.py` / `dataset.py`，负责“数据如何进入模型”。
- **训练评估层**：`scripts/training/*` 与 `scripts/evaluation/*`，负责“模型如何被训练/比较”。
- **质量与发布层**：`test/*` + `.github/workflows/*` + `pyproject.toml`，保障“可回归、可发布、可安装”。

## 9) 结论

这个仓库是一个“**可研究 + 可工程落地**”的时序预训练模型代码库：
1. 在 `src/chronos` 中提供可直接调用的推理 API；
2. 在 `scripts` 中保留训练与评估闭环；
3. 在 `test` 中以 dummy 模型保证快速回归；
4. 在 `.github/workflows` 中自动化质量与发布流程。

