<div align="center">

<a href="https://github.com/zhaopq123"><img src="assets/avatar.png" width="112" height="112" alt="zhaopq"></a>

# zhaopq

**用 AI 把业务落到实处**

<p>
<code>软件开发（AI 落地）</code> · <code>无人零售</code> · <code>社媒运营</code> · <code>腾讯云伙伴业务</code><br>
<sub>无人零售：无人咖啡机 · 无人冰淇淋机 · 无人调酒机</sub>
</p>

[![GitHub](https://img.shields.io/badge/GitHub-zhaopq123-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/zhaopq123)
[![Gitee](https://img.shields.io/badge/Gitee-zhaopq-c71d23?style=flat-square&logo=gitee&logoColor=white)](https://gitee.com/zhaopq)
[![Email](https://img.shields.io/badge/Email-ethan.zhao.dev%40outlook.com-0078D4?style=flat-square&logo=microsoftoutlook&logoColor=white)](mailto:ethan.zhao.dev@outlook.com)

**16 个开源项目** · 6 个 MCP 服务 · 全部 **MIT**

[关于我](#关于我) · [欢迎合作](#欢迎合作) · [开源项目](#全部开源项目)

</div>

---

## 关于我

用 AI 把业务落到实处。目前在做四条业务线：

| 💻 软件开发 | 🏪 无人零售 | 📣 社媒运营 | ☁️ 腾讯云伙伴业务 |
|:---:|:---:|:---:|:---:|
| 软件定制 → AI 落地 | 无人咖啡机 · 无人冰淇淋机 · 无人调酒机 | 内容获客与账号运营 | WorkBuddy Enterprise / 乐享 AI 知识库 / 腾讯会议等产品销售 |

同时持续开源 AI 工具与 MCP 服务：共享记忆、联网搜索、图像视频生成、网文写作、图表设计等，全部 MIT。

**常用技术**：Python · Node.js · Vue 3 · Kotlin · SQLite · Docker

---

## 欢迎合作

| 方向 | 想找 |
|:---|:---|
| **无人零售** | 智能无人咖啡机 · 无人冰淇淋机 · 无人调酒机 —— 点位合作 / 渠道合作 / 设备采购 |
| **WorkBuddy 企业版** | 想把 AI 用进业务的企业客户（腾讯云渠道伙伴） |
| **软件定制开发** | 有官网 / 小程序 / 内部系统 / AI 应用定制需求的企业客户 |

> 💬 有相关需求或资源，欢迎邮件联系：**[ethan.zhao.dev@outlook.com](mailto:ethan.zhao.dev@outlook.com)**

---

## 全部开源项目

按用途分组，点击项目名进入仓库；每个仓库都带安装手册与自检脚本，克隆下来就能跑通。

<!-- SYNC:PROJECTS:START -->
### 🤖 AI 应用与数据（2）

| 项目 | 技术点 |
|---|---|
| **[ai-callbot](https://github.com/zhaopq123/ai-callbot)**<br>AI 语音外呼：配置驱动话术/红线/队列闸门 + Asterisk AMI + AudioSocket 语音桥 | 活动/话术/红线/意图词表 · 开场白（规则/LLM 模板）· 队列/时段/日上限/间隔闸门 · 并发原子抢占 · Asterisk AMI + AudioSocket 语音桥 · 失败通话记 failed · 内置线索获取与字段映射（CSV/SQL/HTTP/web）· 55 测试 |
| **[ai-mailbot](https://github.com/zhaopq123/ai-mailbot)**<br>AI 自动邮件：模板 + LLM 开场白 + 配额/熔断 + SMTP/IMAP + 回信退订 | 模板/变体/案例/签名 + 校验 · LLM 开场白（校验+兜底）· 供给驱动日配额 + 退信熔断 · 多账号配额分摊 · 并发发送锁 · SMTP/IMAP 回信分类与退订抑制 · 内置线索获取与字段映射（CSV/SQL/HTTP/web）· 55 测试 |

### 🛠 应用与自动化（2）

| 项目 | 技术点 |
|---|---|
| **[WorkBuddy-Daily](https://github.com/zhaopq123/WorkBuddy-Daily)**<br>WorkBuddy 每日签到自动化 + 多账号可视化看板 | 多账号看板（Vue 3 + Element Plus + Chart.js）· 官方微信扫码登录 · 操作中心（手动签到/伙伴旅行/抽奖等）· Token 到期检查与账号删除 · 轻量调度器（看门狗/并发保护）· 自动签到/成长任务/互动玩法/自动领奖 · 多渠道推送 |
| **[shunshou](https://github.com/zhaopq123/shunshou)**<br>让 AI 零截图操控安卓手机 | 无障碍服务读屏 · 节点序号精准点击 · 端侧 HTTP + 4 位 token · APK 自更新 · 覆盖安装后无障碍自愈 · 不插线不开开发者模式 · ADB 兜底 |

### 🔌 MCP 服务（6）

| 项目 | 技术点 |
|---|---|
| **[websearch-mcp](https://github.com/zhaopq123/websearch-mcp)**<br>给 AI 的联网搜索服务 | 多引擎直连与代理分流 · 节点池自运维 · 权威源分级 · 代理挂了自动降级直连 · 9 工具 · 466 测试 |
| **[shared-memory-mcp](https://github.com/zhaopq123/shared-memory-mcp)**<br>给 AI Agent 的共享记忆服务 | Markdown+git 存储 · 多租户硬隔离 · 会话生命周期 · 9 工具（+7 别名）· 571 测试 |
| **[mcp-imagegen](https://github.com/zhaopq123/mcp-imagegen)**<br>图片 / 视频生成 MCP 服务器 | 文生图/图生图 · 文生视频/图生视频 · 代码生图/生视频（本地渲染）· 服务端代排队 · 智能退避 · 6 工具 · 713 测试 |
| **[webnovel-mcp](https://github.com/zhaopq123/webnovel-mcp)**<br>长篇网文写作助手 MCP | 任务书 + 章节提交链 + 伏笔台账 · 九维审查 · 断点恢复包 · 老书迁移基线 · 26 工具 · 19 节提示词 · 393 测试 |
| **[social-insight-mcp](https://github.com/zhaopq123/social-insight-mcp)**<br>多平台内容选题分析 MCP | 10 源热点聚合 · 跨源交叉验证 · 账号定位匹配 · 12 工具 · 521 测试 |
| **[diagram-design-mcp](https://github.com/zhaopq123/diagram-design-mcp)**<br>编辑级图表设计系统 MCP | 45 类图表目录 · 8 工具 · 82 图标库 · 单文件 HTML+SVG 产物 · 扁平 schema · 77 测试 |

### 🧰 技能与工具（4）

| 项目 | 技术点 |
|---|---|
| **[writing-master](https://github.com/zhaopq123/writing-master)**<br>写作大师 Skill 套装 | 4 大赛道（长篇·含言情模式 / 剧本 / 剧本杀 / 工具书）· 13 命令 · 82 知识切片 · 29 交付模板 · 655 条自测 |
| **[ego-agent-ctl](https://github.com/zhaopq123/ego-agent-ctl)**<br>ego lite 浏览器状态驱动扩展 | Markdown 结构化页面状态 · 按 id 动作 · 动作后强制回读校验 · 失败诊断闭环 |
| **[gen-media](https://github.com/zhaopq123/gen-media)**<br>通用 OpenAI 兼容图片/视频生成技能 | 一个端点走多家上游 · 文生图/图生图/文生视频 · 产物本地持久化 |
| **[phone-control-skill](https://github.com/zhaopq123/phone-control-skill)**<br>安卓手机控制技能（**已演进为 shunshou**） | UI 树按文字点击 · uiautomator2 快路 · OCR 兜底 · 多机并发 · 保留作 adb 路径参考 |

### 📦 模板与示例（2）

| 项目 | 技术点 |
|---|---|
| **[repo-template](https://github.com/zhaopq123/repo-template)**<br>我的开源仓库模板 | README 骨架 · MIT · 通用 .gitignore |
| **[html](https://github.com/zhaopq123/html)**<br>单文件 HTML 页面合集 | 零构建 · 零依赖 · 断网可开 · 配置卡 / 检查清单 / 汇报页 |

<!-- SYNC:PROJECTS:END -->

> 🇨🇳 以上项目在 **[Gitee](https://gitee.com/zhaopq)** 同步镜像（国内直连） · 每个仓库都带安装手册与真机自检脚本，克隆下来就能跑通，不用自己摸索。
