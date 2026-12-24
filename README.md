# K4 元审计调度器（审计其自我审计） · 千界花园（K 系）


> [!NOTE]
> **📌 仓库状态** · 🟢 活跃 · `Python` · 最近推送 2026-12-25 · 提交历史见 [commits](https://github.com/YIMENGLAOSHI/garden-meta-audit/commits/main) · **千界花园 K4 系**
> 🏠 [账户主页](https://github.com/YIMENGLAOSHI) ｜ 🗂 [全目录 garden-index](https://github.com/YIMENGLAOSHI/garden-index) ｜ 📜 [运营登记 garden-registry](https://github.com/YIMENGLAOSHI/garden-registry)

对全部 garden-* 仓执行只读元审计：结构完整性/台账 schema/垃圾文件/CI 结论/FCF 迁移状态；公开报告，不改任何仓。

## 仓库档案

| 项 | 值 |
|---|---|
| 一句话定位 | 元审计调度器（审计其自我审计） |
| 所属体系 | 千界花园 K4 系 |
| 主语言 | Python |
| 提交 / 最近推送 | 34 次提交 / 2026-12-10 |
| 当前状态 | 🟢 活跃 |
| 根目录内容 | `LICENSE` `NOTICE.md` `docs/` `ledger/` `patents/` `records/` `templates/` `tools/` |

> 本仓公开的是**方法、模板与可核对记录**，不是既成结论。判定与数字以带锚点的 `docs/` / `ledger/` 记录为准；未经外部复核的主张一律默认 **Suspended**，编译或自检通过不等于语义正确。

## 目录说明

| 目录 | 用途 |
|---|---|
| `tools/` | `garden_audit.py` 元审计调度器（只读，不改任何仓） |
| `records/` | 历次元审计输出（json + md 报告） |
| `docs/` | 立项说明书、数据纪律、复用矩阵等治理文档 |
| `templates/` | 预注册模板、阶段门评审表 |
| `ledger/` | 追加式台账：每条判定的五态结论与原始文件哈希，只追加不改写 |
| `patents/` | 专利判定说明（不立/模板/草案） |

## 复现命令

```bash
# 依赖（与 CI 一致）
python3 -m pip install -r requirements.txt
python3 -c "import requests"

# 语法与台账自检
python3 -m compileall -q tools
```

**未在本机验证**：
- `python3 tools/garden_audit.py --out records` 需要 `requests`、GitHub token 与网络；本机未装依赖，**未在本机验证**（CI 也只做编译与依赖冒烟）。

## 🔗 关联项目

| 项目 | 关系 |
|---|---|
| [garden-index](https://github.com/YIMENGLAOSHI/garden-index) | 目录交叉核对 |
| [garden-fcf](https://github.com/YIMENGLAOSHI/garden-fcf) | FCF 迁移状态 |
| [garden-null-registry](https://github.com/YIMENGLAOSHI/garden-null-registry) | 台账一致性 |

**完整目录**：[garden-index](https://github.com/YIMENGLAOSHI/garden-index)

---

**跨线连接层**：[映射表](https://github.com/YIMENGLAOSHI/garden-crosswalk) · [领域模板](https://github.com/YIMENGLAOSHI/garden-templates) · [端到端演示](https://github.com/YIMENGLAOSHI/garden-demo) · [总索引](https://github.com/YIMENGLAOSHI/garden-index)
