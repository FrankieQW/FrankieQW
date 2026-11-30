# 项目工作流与 Agent 规则

本文件约定本项目的目录结构、文件组织方式，以及 agent 在本项目中必须遵守的规则。通用行为准则见全局 `AGENTS.md`，此处只写本项目特有内容。

## 1. 项目构建

```
logs/                    训练日志，按实验名分目录：logs/<exp_name>/
results/                 结果输出，按类型和实验名分目录：
  ├─ inference/          推理结果：results/inference/<exp_name>/
  └─ visualization/      可视化结果：results/visualization/<exp_name>/
checkpoint/              训练权重：checkpoint/<exp_name>/
tools/                   可复用的脚本与工具（纳入版本控制）
backup/                  需要保留但不参与运行的备份
tmp/                     临时产物，可随时清空
Index.md                 项目索引：实验、结果、checkpoint 的清单与入口
Guide.md                 使用指南：如何安装、配置、运行、复现本项目（纳入版本控制）
README.md                项目介绍：定位、方法、依赖、许可证
```

- 实验统一用一个 `exp_name` 命名，`logs/`、`results/inference/`、`results/visualization/`、`checkpoint/` 下的子目录名必须一致，便于关联。
- 推理结果只放 `results/inference/`，图像、曲线、视频等可视化产物只放 `results/visualization/`，不要混放。
- `logs/` 只放日志文本；不要把权重、大结果写进 `logs/`。
- `checkpoint/` 是长期资产，默认不提交、不删除、不覆盖已有实验。

## 2. 文件组织与命名

- 目录名、文件名用小写 + 下划线；实验目录名由用户指定或沿用现有格式，保持各目录一致。
- 一次实验的所有产物落在同名目录下，不散落在根目录。
- 已有 `tools/` 里的脚本优先复用；新增通用脚本放在 `tools/` 并注明用途。
- 大文件（权重、数据集、大日志）不读入上下文，只用路径和命令操作。

## 3. 写入位置规则

| 产物类型 | 放置位置 |
|---|---|
| 临时脚本、调试输出 | `tmp/` |
| 可复用工具/脚本 | `tools/` |
| 训练日志 | `logs/<exp_name>/` |
| 推理结果 | `results/inference/<exp_name>/` |
| 可视化结果（图像/曲线/视频） | `results/visualization/<exp_name>/` |
| 训练权重 | `checkpoint/<exp_name>/` |
| 文档 | 根目录 `README.md` / `Guide.md` / `Index.md` |

- 禁止在仓库根目录随意新增文件；根目录只放文档和项目级配置。

## 4. 实验运行

- 训练、推理、大批量评估等长任务在后台运行，日志写入 `logs/<exp_name>/`，不要阻塞对话。
- 任何实验都要留下可复现信息（配置、随机种子、命令），写入 `logs/` 或实验目录。

## 5. 项目禁止事项

- 禁止删除或覆盖 `backup/` 及已存在的实验目录。
- 禁止未经确认就重命名、移动实验目录或产物文件；必须改时同步更新 `Index.md` 与相关路径。

## 6. 文档同步

- 新增实验或结果 → 更新 `Index.md`（实验名、位置、结论、日期）。
- 新增依赖、运行方式、环境配置 → 更新 `Guide.md`。
- 项目定位、目录结构或方法发生变化 → 更新 `README.md` 和本文件。

## 7. 版本控制与备份

- 进 git：代码、配置、`tools/`、`Guide.md` 及其他文档、小型可复现结果。
- 不进 git：`checkpoint/`、`logs/`、`tmp/`、大结果文件、数据集（用 `.gitignore` 排除）。
- 需要长期保留但不入库的内容放 `backup/` 或外部存储，并在 `Index.md` 记录位置。