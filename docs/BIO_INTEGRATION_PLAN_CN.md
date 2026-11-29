# Cloudra 生信整合方案（路线图 v3）

> 状态：**草案（bio-integration-p0 分支，已剔除第三方商业代理与外部插件依赖）** · 更新日期：2026-11-29
> 目标：将 Cloudra 从计算化学 Agent 扩展为覆盖结构生物学、组学、药物发现的自动科研平台。
> 结论先行：纯开源 MCP 3 组核心（含 2,700+ 子工具）+ Cloudra 原生生信 SKILL ~5 份 + 自研工具封装 ~9 个 + 验收基准 1 个。

---

## 1. 设计原则

1. **不自建已有免费轮子**：数据查询/文献层全部走纯开源 MCP（零代码接入），SOP 层基于社区开放规范（scverse / nf-core 等）编写 Cloudra 原生 `SKILL.md`。
2. **自研只做两类事**：① 重型 GPU 推理（结构预测/设计），走 `submit_compute_job` 调度；② 高频薄封装（Agent 需要 JS 协议直接编排的原语）。
3. **长尾工具不封装**：装进运行环境 + 写 `SKILL.md` 教 Agent 用 `bash` 调用（fastp、seqkit、MAFFT 等）。
4. **合规优先**：引入任何数据源先审 license（见 §9）。

## 2. 现状盘点（已有的生信底座）

| 已有能力 | 位置 | 生信用途 |
|---|---|---|
| `pdb_inspect` / `pdb_clean` / `pymol_render` / `format_converter` | `cloudra/tools/` | 蛋白结构查看已具雏形 |
| 全套 MD（RMSD/RMSF/RDF/MSD） | registry | 蛋白-配体结合、构象分析下游 |
| QM/TS/IRC/NEB + DAG 机理图 | `cloudra/dag/` | 酶催化机理、反应能垒的验证层 |
| `molecular-docking` skill | `cloudra/skills/` | P4 方向 SOP 已在，缺工具封装 |
| `search`（OpenAlex/arXiv 后端） | `cloudra/tools/Searchtool/` | 文献检索，缺 PubMed/ClinicalTrials 专精后端 |
| 四种扩展点：工具注册表 / Python 插件 / MCP / SKILL.md | `cloudra/tools/registry.py`、`cloudra/runtime_v2/plugins.py`、`cloudra/tools/mcp.py`、`cloudra/skills/` | 本方案的落点 |
| chem-kb 知识插件（SQLite KG + 证据等级卡片） | `cloudra/knowledge/plugin.py` | bio-kb 的镜像模板 |

## 3. 四层接入架构

```
┌─ 验收层：BixBench（custom_rollout 接入）
├─ 工具层：自研 ~9 个封装（GPU 件走 scheduler）
├─ SOP 层：Cloudra 原生生信 SKILL.md ~5 份（基于社区开放规范编写）
└─ 数据层：纯开源 MCP 3 组核心（config.yaml 零代码）
```

## 4. 阶段计划

| 阶段 | 内容 | 交付物 | 工作量 |
|---|---|---|---|
| **P0 数据层** | 3 个核心开源 MCP（BioMCP + Open Targets + ToolUniverse）接入与验证 | `config.yaml` / `config.example.yaml` + 连通性测试 | 零代码 |
| **P1 SOP 层** | 基于开源社区规范编写 Cloudra 原生生信 `SKILL.md`（待独立设计，不引入外部闭源/商业平台插件） | `cloudra/skills/` 原生生信目录（后续独立编写） | 低 |
| **P2 结构漏斗** | ESMFold（粗筛）→ ColabFold（精算）→ Boltz-2（复合物+亲和力），走 scheduler | `structure_predict` 等工具 | 中（需 GPU） |
| **P3 组学** | Scanpy/scvi-tools 封装 + PyDESeq2 + decoupler | 组学分析工具组 | 中 |
| **P4 对接/药物** | Vina/DiffDock 封装 + DeepPurpose 活性 | 对接工具组（skill 已在） | 中 |
| **P5 设计闭环** | RFdiffusion + ProteinMPNN + 自建 binder 验收 SOP | design→predict→validate 闭环 | 高（需 GPU） |
| **P6 验收** | BixBench 子集跑分 + 报告 | `cloudra/benchmark/` 适配器 | 低 |
| backlog | 文献层 PaperQA2 嵌入、bio-kb 证据卡片、MS 谱图、成像（cellpose/Squidpy）、Synapse/Consensus | 按需启动 | — |

## 5. P0：MCP 数据层（立即可接，纯开源非商业托管）

来源：[BioMCP](https://github.com/genomoncology/biomcp)（MIT，本地 stdio 自托管）+ [Open Targets Platform MCP](https://github.com/opentargets/platform-mcp)（Apache-2.0，EMBL-EBI 官方）+ [Harvard ToolUniverse](https://github.com/mims-harvard/tooluniverse)（Apache-2.0，2,700+ 工具含 ChEMBL/bioRxiv/UniProt）。全部经 Cloudra `MCPToolManager` 握手与真实查询实测通过。

### 立即可接（无账号无 key）

```yaml
mcp_servers:
  biomcp:          # PubMed/Europe PMC 文献、ClinicalTrials.gov 临床试验、变异/基因/药物/openFDA（MIT，stdio 自托管）
    command: uvx
    args: ["--from", "biomcp-python", "biomcp", "run"]
    env:
      PYTHONIOENCODING: "utf-8"
  opentargets:     # 靶点-疾病关联（EMBL-EBI 官方 platform-mcp，Apache-2.0）
    url: https://mcp.platform.opentargets.org/mcp
  tooluniverse:    # Harvard Zitnik lab，2700+ 工具含 ChEMBL/bioRxiv/UniProt 等（Apache-2.0）
    command: uvx
    args: ["tooluniverse"]
    env:
      PYTHONIOENCODING: "utf-8"
      TOOLUNIVERSE_LOG_LEVEL: "ERROR"
      FASTMCP_LOG_LEVEL: "ERROR"
      FASTMCP_SHOW_SERVER_BANNER: "false"
```

注意：远程连接只写 `url`（可选 `headers`），本地连接只写 `command/args/env/cwd`，**无 `type` 字段**（见 `docs/CONFIGURATION_CN.md` 与 `cloudra/infra/config.py` 的 `MCPStdioServerConfig | MCPHTTPServerConfig`，均 `extra="forbid"`）。需安装 `cloudra[mcp]` 依赖，且 `biomcp` / `tooluniverse` 需环境中可用 `uvx`。

### 次级（有免费账号即接）

| 服务 | 接入 | 备注 |
|---|---|---|
| Synapse（Sage Bionetworks） | 本地 stdio + `SYNAPSE_PAT`（[synapse-mcp](https://github.com/Sage-Bionetworks/synapse-mcp)，MIT） | 70+ 工具；ToS 禁数据再分发，走本地 PAT |
| Consensus | http + `Authorization: Bearer $KEY` | 免费档可用，超额 $0.05/次；headless 用 API key |

### 排除（需商业账号或不可用）

Benchling（无公开免费 MCP 端点）、Owkin（端点 403，疑 WAF）、10x txg-mcp（需 10x 云订阅）、Wiley / BioRender（商业订阅）。BioRender 仅科研插画需要，可跳过。

### 隔离与自托管稳定性

- **`biomcp` 隔离运行**：`biomcp-python` 上游锁定 `mcp<2`，不可直接安装进 `cloudra[mcp]`（要求 `mcp>=2,<3`）的 `.venv`；统一通过 `uvx --from biomcp-python biomcp run` 隔离执行，本地直连 NCBI/Europe PMC/ClinicalTrials.gov 官方接口，不依赖任何第三方商业公司托管代理。
- **并发握手**：`cloudra/tools/mcp.py` 已采用按配置顺序收集、各服务独立 task 隔离的并发握手机制，避免多服务串行初始化触发启动超时。

## 6. P1：SKILL 层（Cloudra 原生生信 SOP 规划）

Cloudra 的 `cloudra/skills/<name>/SKILL.md`（frontmatter：`name`/`description`/`license`/`metadata`）用于沉淀可复现科研工作流，后续基于一手学术文献与开源工具官方文档独立编写（不直接搬运外部商业平台插件目录），正文统一调用 Cloudra 原生工具（`bash`/`read`/`write`/`submit_compute_job`）与 P0 开源 MCP 工具（`mcp__biomcp__*`、`mcp__opentargets__*`、`mcp__tooluniverse__*`）：

| Skill（规划中） | 依据的一手开放规范 | 内容 | 对应阶段 |
|---|---|---|---|
| `single-cell-rna-qc` | scverse / scanpy MAD 质控最佳实践 | 单细胞 RNA-seq 质控 SOP 与脚本 | P3 |
| `scvi-tools` | scvi-tools 官方文档 | scVI/scANVI/totalVI 整合/批次校正/多模态 | P3 |
| `nextflow-development` | nf-core（rnaseq/sarek/atacseq）与 NCBI/ENA 文档 | GEO/SRA 公共数据获取与 Nextflow 流水线编排 | P3 可选 |
| `binder-validation` | 蛋白设计开源社区评估准则（Boltz-2/ESMFold/序列可开发性） | de novo binder 独立复测/developability/dossier | P5 验收 |
| `scientific-problem-selection` | 经典科研选题与实验设计方法论（Cell 2024 等） | 科研选题方法论，可与 research-pipeline 流程互补 | 立项增强 |

## 7. P2-P5：自研工具层（~9 个封装）

### P2 结构三级漏斗（走 `submit_compute_job`，需 GPU）

| 工具 | 引擎 | 定位 |
|---|---|---|
| `structure_predict_quick` | ESMFold | 秒级粗筛，免 MSA |
| `structure_predict` | ColabFold (AF2) | 精算，含配体模式 |
| `complex_predict` | [Boltz-2](https://github.com/jwohlwend/boltz) | 蛋白/DNA/RNA/小分子共折叠 + **结合亲和力**（喂给 DAG 机理图当证据） |

### P4 对接/药物发现

| 工具 | 引擎 | 备注 |
|---|---|---|
| `dock_ligand` | AutoDock Vina / DiffDock | `molecular-docking` skill 已在 |
| `activity_predict` | DeepPurpose | 配合 ToolUniverse（ChEMBL 子工具）的活性数据 |

### P5 设计闭环

| 工具 | 引擎 | 备注 |
|---|---|---|
| `protein_backbone_generate` | RFdiffusion | 需 GPU（Mac 本地跑不动，走 SSH/SLURM 远程节点） |
| `protein_sequence_design` | ProteinMPNN | 闭环：生成→序列→Boltz-2 复测→自建 binder 验收 SOP |

### P3 组学 + 文献增强（backlog 优先级最高项）

| 项 | 引擎 | 备注 |
|---|---|---|
| 组学工具组 | Scanpy/scvi-tools/PyDESeq2/decoupler | 薄封装核心步骤，其余走 SKILL.md + bash |
| `paper_qa` | [PaperQA2](https://github.com/Future-House/paper-qa)（Apache-2.0） | 可嵌入 Python 库，本地 PDF 语料带引用问答；LiteLLM 可接自有端点；**pin 版本**（v5 有破坏性变更，CalVer 迭代快） |

## 8. P6：验收基准（BixBench）

- [BixBench](https://github.com/Future-House/BixBench)（Apache-2.0）：205 题 / 60 个真实已发表论文的 Jupyter capsules，数据在 HuggingFace `futurehouse/BixBench`。
- 接入点：实现 `generate_trajectories.py` 的 `custom_rollout`，输出其 JSON trajectory 格式，`postprocessing.py` 打分。
- 执行环境复用其 Docker 镜像 `futurehouse/bixbench:aviary-notebook-env`（内置常用生信包），可同时充当 Cloudra 生信工具沙箱底座。
- **策略**：先跑 zero-shot 子集（全量 agentic 评测 24-48h + 大额 API 费），作为"生信自动研究能力"的量化基线（注意各评测题集版本与协议互不可比，只用同题集同协议自比）。

## 9. License 与合规清单

| 资产 | License | 注意 |
|---|---|---|
| BioMCP (`genomoncology/biomcp`) | MIT | 通过 `uvx` 隔离运行，避免与 `mcp>=2` 冲突 |
| Open Targets MCP | Apache-2.0 | EMBL-EBI 官方托管 / 可自部署 |
| ToolUniverse | Apache-2.0 | 无 |
| BixBench / PaperQA2 / ChEMBL 数据 | Apache-2.0 / EMBL-EBI 开放 | 无 |
| [snap-stanford/Biomni](https://github.com/snap-stanford/Biomni) | 代码 Apache-2.0，**数据湖有雷** | DisGeNET/miRTarBase/miRDB 等仅限非商用（NC-only），COSMIC/OMIM 等需商用授权；只借代码思想（`tool_description` 元数据格式、`create_mcp_server` 反向暴露、`commercial_mode` 过滤开关），**不引数据湖** |
| Synapse 数据 | 平台 ToS | 禁再分发，仅本地分析 |

## 10. 调研排雷记录（避免误信）

1. **Biomni "BixBench 88.7%" 是营销数字**：出自其商业衍生公司 Phylo 自建的 50 题子集（BixBench-Verified-50）自报；同一产品在完整版 BixBench 上仅 52.2%。引用分数时注明题集版本。
2. **BiomniGEM 不存在**：为吉林大学 iGEM 2025 团队项目的撞名。
3. **FutureHouse 平台 agent（Crow/Falcon/Owl/Wren/Kosmos）全部闭源**；开源的只有库与基准（paper-qa、BixBench、Finch、aviary/ldp）。
4. **ether0**（FutureHouse，Apache-2.0）：开放权重的化学推理模型，化学侧微调的候选底座，仓库不含训练代码。

## 11. 参考

- [BioMCP](https://github.com/genomoncology/biomcp) · [ToolUniverse](https://github.com/mims-harvard/tooluniverse)（[论文](https://arxiv.org/abs/2509.23426)）· [Open Targets MCP](https://github.com/opentargets/platform-mcp) · [synapse-mcp](https://github.com/Sage-Bionetworks/synapse-mcp)
- [PaperQA2](https://github.com/Future-House/paper-qa)（[超人文献综合论文](https://arxiv.org/abs/2409.13740)）· [BixBench](https://github.com/Future-House/BixBench)（[论文](https://arxiv.org/abs/2503.00096)）
- [Boltz-2](https://github.com/jwohlwend/boltz) · [Biomni](https://github.com/snap-stanford/Biomni)（[license 说明](https://github.com/snap-stanford/Biomni/blob/main/license_info.md)）
