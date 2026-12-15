<div align="center">

# Hi, I'm Chu Xiangzhe 👋

**AI Agent / LLM 应用开发 · RPA 自动化**

把大模型的「概率性输出」，用校验规则、人工闸门与确定性执行，约束成可交付的业务流程。

> 目前在找 **AI Agent / 大模型应用开发** 方向的岗位，欢迎通过 GitHub 或简历联系。

[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Coze](https://img.shields.io/badge/Coze-4B53F2?style=flat-square)](https://www.coze.cn/)
[![RAG](https://img.shields.io/badge/RAG-0EA5E9?style=flat-square)](#)
[![RPA](https://img.shields.io/badge/RPA-16A34A?style=flat-square)](#)
[![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)](https://git-scm.com/)

</div>

---

## 🧩 我在做什么

| 方向 | 关注的问题 |
| :-- | :-- |
| **Agent 编排** | 多分支工作流、结构化抽取、缺失字段拦截、人工确认闸门 |
| **LLM 应用落地** | Prompt 工程、RAG 知识库、多模型路由、输出合规校验 |
| **RPA 自动化** | 多系统对接、任务队列监控、异常捕获与失败重试、数据落表与回写 |

## 🚀 精选项目

| # | 项目 | 一句话说明 | 关键词 |
| :-: | :-- | :-- | :-- |
| 01 | **[invoice-extraction-agent](https://github.com/hdjd1/invoice-extraction-agent)** | 开票智能体（脱敏复刻）：报文 → LLM 抽取 → 缺失字段拦截 → 人工确认 → Excel → RPA | `Coze` `Python` `校验闸门` |
| 02 | **[dingtalk-reimbursement-rpa](https://github.com/hdjd1/dingtalk-reimbursement-rpa)** | 钉钉报销自动化（脱敏复刻）：审批 API 分页取数 → 附件下载 → Excel 月报 → 钉钉回传 | `钉钉 API` `Python` `Excel` |
| 03 | **[coze-copywriting-agent](https://github.com/hdjd1/coze-copywriting-agent)** | Coze 文案生成智能体（脱敏复刻）：RAG 知识库 + 多平台分支 + 敏感词合规检测 | `Coze` `RAG` `Prompt` |
| 04 | **[RPA-Agent-Portfolio](https://github.com/hdjd1/RPA-Agent-Portfolio)** | RPA + Agent 实战作品集：电商发货、商品采集、微信自动化、数据分析 | `RPA` `Python` `自动化` |

> **01 · invoice-extraction-agent** — 重点不在"接一个大模型"，而在**用确定性校验把模型的不确定性挡在开票动作之前**：占位符缺失拦截、必填与数值校验、人工确认闸门、Excel 交接复用既有 RPA。含 Python 校验层与单元测试，`python demo.py` 可直接运行。

> **02 · dingtalk-reimbursement-rpa** — 独立打通「钉钉原生 OA 审批 → 分页取数 → 附件下载 → Excel 月报 → 钉钉回传」。重点处理真实接口边界：nextToken 翻页与去重、附件链接 15 分钟失效、批量下载 403 重试、文件头嗅探、21 位编号文本化与重复执行幂等。含 16 条离线单元测试。

> **03 · coze-copywriting-agent** — 输入产品需求，按平台分支自动产出小红书 / 公众号文案；知识库检索增强降低幻觉，生成后经敏感词检测再输出。仓库保留了工作流设计、Prompt 模板与合规检测脚本。

> **04 · RPA-Agent-Portfolio** — 多个 RPA 场景的实践合集，覆盖页面操作、数据采集、异常捕获与日志留痕等通用模式。

## 📂 项目地图

<table>
<tr>
<td valign="top" width="50%">

**🤖 AI Agent & LLM**

- [invoice-extraction-agent](https://github.com/hdjd1/invoice-extraction-agent)
- [coze-copywriting-agent](https://github.com/hdjd1/coze-copywriting-agent)

**⚙️ RPA 自动化**

- [dingtalk-reimbursement-rpa](https://github.com/hdjd1/dingtalk-reimbursement-rpa)
- [RPA-Agent-Portfolio](https://github.com/hdjd1/RPA-Agent-Portfolio)
- [ecommerce-deliver-rpa](https://github.com/hdjd1/ecommerce-deliver-rpa)
- [vip-mobile-rpa](https://github.com/hdjd1/vip-mobile-rpa)
- [wechat-friend-rpa](https://github.com/hdjd1/wechat-friend-rpa)

</td>
<td valign="top" width="50%">

**🧱 全栈开发**

- [food-order-miniprogram](https://github.com/hdjd1/food-order-miniprogram) — 扫码点餐小程序
- [Personal-Technical-Blog-System](https://github.com/hdjd1/Personal-Technical-Blog-System) — 博客系统

**📊 数据分析**

- [iris-data-analysis](https://github.com/hdjd1/iris-data-analysis) — 鸢尾花分类对比实验

</td>
</tr>
</table>

## 🛠 技术栈

| 分类 | 内容 |
| :-- | :-- |
| **模型与平台** | Coze 工作流 · DeepSeek · GLM · Qwen-Max（OCR） |
| **Agent 工程** | 结构化抽取 · 字段校验与回问 · 人工确认闸门 · RAG 知识库 |
| **自动化** | 实在Agent RPA · RESTful API 对接 · 钉钉开放平台 API · Excel 交接 · 日志分析 |
| **基础工程** | Python · MySQL · Git |

---

<div align="center">

<sub>本主页所有仓库均为个人学习与项目经验的**脱敏复刻版**，不含任何前雇主的代码、业务数据或客户信息。</sub>

</div>
