# Polytype

> 端侧小模型驱动的 **中 / 英 / 日 免切换混输引擎**（On-device small-model IME engine for seamless CN/EN/JP mixed-language typing without mode switching）.

## 1. 背景与痛点

在多语种日常输入中，传统输入法有三个高频痛点：

1. **频繁切换打断心流**：在中、英、日三语（或中英双语）之间每天需要反复按切换键，稍不留神就打出一串乱码或切过头。
2. **中英混排与技术缩写体验差**：在中文模式下输入英文缩写（如 `wozenmeyongllmshixian` 或按 `Shift` 输入 `LLM`），常被拆成简拼或变成带多余空格的 `我怎么用L L M实现`。
3. **跨平台空白**：日语开源社区已有 **Meltype**（基于本地神经网络转换引擎 Zenzai + Mozc 实现日英免切换），但 **ChromeOS** 以及 **中文 / 中英日三语** 场景下目前缺乏轻量化、全本地、可复用的开源端侧方案。

**Polytype** 的目标不是从零重造各操作系统的输入法壳子，而是打造一个**通用、低延迟、全离线的端侧混输小模型与标准本地推理接口**，让 ChromeOS、macOS、Windows、Linux 上的输入法前端都能直接接入。

---

## 2. 核心架构：一个模型，多端复用

```mermaid
flowchart LR
    subgraph Frontends["轻量前端壳子（复用成熟生态）"]
        CB["Chromebook<br/>chrome.input.ime 扩展<br/>默认模式: zh_ja_en"]
        MAC["macOS<br/>Rime 鼠须管 (Squirrel) + Lua<br/>或全局快捷键原地转换<br/>默认模式: zh_en"]
        OTHER["Windows / Linux<br/>Rime (小狼毫 / Fcitx5-Rime)<br/>自定义模式"]
    end

    subgraph Engine["Polytype 本地推理服务（llama.cpp / MLX / ONNX）"]
        API["统一接口<br/>{mode, ctx, raw_input} -> candidates[]"]
        MODEL["端侧微调小模型<br/>Qwen2.5-0.5B Q4 (~350MB)"]
        MASK["模式级硬约束（Logits Mask）<br/>zh_en 模式屏蔽所有假名 Token"]
    end

    CB --> API
    MAC --> API
    OTHER --> API
    API --> MODEL
    MODEL --> MASK
```

### 关键设计亮点

- **单模型多模式（双语 / 三语零干扰）**
  - 通过 1 个控制符区分语言集合，避免只用中英的用户被日语假名误触发干扰：
    - `<|zh_en|>`：纯中英混输。推理层同时在 Logits 中将所有平假名 / 片假名 Token 概率设为 `-∞`，从数学上保证 **100% 不输出日文**。
    - `<|zh_ja_en|>`：中英日三语自动分流，结合光标前上下文做消歧。
    - `<|ja_en|>`：纯日英混输。
- **单一连续缓冲 + 统一排版（根治 `L L M` 空格问题）**
  - 原始按键在进入推理前保持连续缓冲，不在大小写切换时中途切碎上屏；
  - 英文单词与技术缩写作为原子 Token 整体保留（并支持全小写按键自动还原大小写，如 `llm` → `LLM`）；
  - 空格仅在最终 CJK 与英文 Token 的边界统一生成。
- **极简控制符协议（省 Token = 降延迟）**
  - 摒弃冗长的 ChatML System Prompt，借鉴 Zenzai 采用紧凑格式，减少 Prefill 开销：
    ```text
    输入：<|zh_en|><|ctx|>{光标前最多20字}<|in|>{原始按键串}<|out|>
    输出：{转换后文本}<|eos|>
    ```
  - 解码时使用 Beam Search（beam = 3–5）一次生成多条候选，天然适配所有输入法的候选栏。

---

## 3. 预期输入示例

| 模式 | 原始按键（全程无需切输入法） | 目标输出 |
| :--- | :--- | :--- |
| `<\|zh_en\|>` | `wozenmeyongllmshixian` | `我怎么用 LLM 实现` |
| `<\|zh_en\|>` | `jintian de PR yijing merge le` | `今天的 PR 已经 merge 了` |
| `<\|zh_ja_en\|>` | `LLMwotsukattejissousuru` | `LLMを使って実装する` |
| `<\|zh_ja_en\|>` | `kyou no kaigi ha 3ji kara` | `今日の会議は3時から` |
| 任意模式 | `git commit -m "fix typo"` | `git commit -m "fix typo"` |

---

## 4. 模型与数据训练方案

- **基座模型**：`Qwen2.5-0.5B`（或 `Qwen3-0.6B`）**Base 版**
  - 对中、英、日三语 BPE 压缩率高，自带丰富技术专有名词知识；
  - Q4 量化体积约 350–400MB，在 Apple Silicon Mac 上可达 150+ tok/s（单句 30–50ms）。
- **反向按键合成管线（计划规模：20 万 – 50 万条）**
  - **语料配比**：中英混排（技术文档 / 社区对话）+ 日英混排 + 纯英文 / CLI 命令 + 少量三语混排。
  - **拟真按键模拟器（Text → Keystrokes）**：
    - 中文：`pypinyin` 转无声调拼音，按比例注入简拼、模糊音（`n/l`、`z/zh`）与少量邻键误触；
    - 日语：`pykakasi` / `MeCab` 转罗马音，混合 Hepburn 与训令式拼法；
    - 英文：50% 概率故意转为全小写（如 `LLM` → `llm`、`TypeScript` → `typescript`），训练模型根据语境还原大小写；
    - 空格：随机混合带/不带边界空格的按键串。
- **核心评测指标**
  - 整句 Exact Match（EM）
  - 字符错误率（CER）
  - 英文词完整保留率（不吞词、不拆空格）
  - 端侧 P95 推理延迟（ms）

---

## 5. 预估成本与路线图（Roadmap）

### 预估花费（全本地运行，零月费）
- **数据合成**：USD 0 – 10（开源语料 + 本地脚本为主）
- **GPU 微调**：USD 15 – 40（单卡 4090 / A100 跑 3 epoch 仅需 2–4 小时，含 4–5 轮迭代）
- **后续使用**：USD 0 / 月（GGUF / MLX / ONNX 全离线推理）

### 阶段规划
- [ ] **Phase 0：端侧基准测速** — 在 Chromebook (Crostini) 与 Mac 上实测 `Qwen2.5-0.5B-Q4` 的真实 `llama.cpp` 推理速度，确定延迟基线。
- [ ] **Phase 1：数据与 V1 模型闭环（~1 周）** — 构建 100–500 条高难回归评测集 + 反向按键合成脚本，完成 V1 微调与 GGUF 导出，提供本地网页沙盒 / Mac 快捷键体验。
- [ ] **Phase 2：双端日常可用（~1–2 周）** — 实现 ChromeOS `chrome.input.ime` 扩展（三语模式）与 macOS Rime 鼠须管 Lua 插件（纯中英 + 假名屏蔽模式）。
- [ ] **Phase 3：迭代与开源通用化（~2–3 周）** — 收集真实 Bad Cases 重训迭代，完善标准本地推理协议与 Rime 接入文档，发布开源权重与评测集。
