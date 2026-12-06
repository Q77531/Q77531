# Q Section

Vehicle engineering student. Obsidian + AI workflows, cut open.

「Q的截面」：每期切开一个 Obsidian 流程，看看里面怎么运作。

<img src="assets/qsection-cover.png" width="360" alt="Q的截面封面">

## Q-Section

自建 Obsidian 插件。当前版本 **0.18.5**。

- **Q 截面**：只读六模块，项目 / 领域 / 内容 / 任务 / 复习状态一眼看完。
- **Q 操作台**：专注、打卡、速记、写作目标、关系、新建、路由和体检；最近专注记录可改时长 / 删除单条。
- **Q 日历**：月 / 周 / 3 天 / 日视图；日程、倒数日与专注计时联动；日程可导出 `.ics` 到手机日历（Apple / Google / Outlook / Android）。
- **Q 阅读**：EPUB 书架、目录、章节阅读、进度、四色划线 / 读后感；EPUB 链接 / 文件树双击直接进入 Q 阅读，书架随新增 / 删除 / 重命名 EPUB 自动刷新；阅读笔记写入 `03_Resources/阅读/`，`routing: false`。
- **自动路由**：读 frontmatter 的 `type` / `status` / `topic` / `content_stage`，用 Obsidian FileManager 移动文件。
- **主题**：Q 独立浅色 / 深色 / 玻璃主题，不覆盖原主题；Q 阅读跟随 Q-Section 主题。
- **复习**：`review_status / review_round / last_review / next_review` 统一口径，Q 截面、学习总览和英语 / 高数 Base 一致。

### 安装 / 更新

1. 把分发包里的 `main.js`、`styles.css`、`manifest.json` 放入 `<vault>/.obsidian/plugins/qsection/`。
2. 重启 Obsidian，在社区插件中启用 Q-Section。
3. 更新时替换这三个文件，保留 `data.json`。

### 更新记录

- **0.18.5**：Q 操作台新增「最近专注记录」：可改单条时长（1–720 分钟）或删除整条；只改 Q 截面统计，不改日笔记；保存后 Q 截面专注页自动刷新。
- **0.18.4**：Q 阅读修复：EPUB 链接 / 文件树双击直接进入 Q 阅读，不再弹系统「选择应用」；书架在新增 / 删除 / 重命名 EPUB 后自动刷新。
- **0.18.3**：Q 日历新增「导出」：当前视图 / 未来一个月 / 一季度 / 半年 / 一年，生成标准 `.ics`；只导 `### 今日安排` 日程块，排除专注记录；定时日程可选 0 / 5 / 10 / 15 / 30 分钟提醒；Apple / Google / Outlook / Android 通用。
- **0.18.2**：新增 Q 阅读：EPUB 书架、目录、章节阅读、进度、四色划线 / 读后感；阅读笔记写入 `03_Resources/阅读/`，`routing: false`；深色模式对比度修复。
- **0.18.1**：Q 阅读正文可选、封面 / 重置、已有高亮、四色 / 可选读后感、高亮笔记列表与角标。
- **0.18.0**：Q 阅读首版入口。
- **0.17.10**：Q 操作台新增「刷新 Q 插件（同步后）」；同步后打卡、专注集、收藏、倒数日不显示时，点一下重新读取。
- **0.17.9**：Up Next 的「正在进行」同时显示原时间范围；其余行为保持 0.17.8。
- **0.17.8**：Up Next 包含正在进行的事件，时间块结束后才消失；时间轴显示「正在进行」badge 和橙色描边；其余行为保持 0.17.7。
- **0.17.7**：Q 日历 Up Next 不再显示今天已结束的日程；侧栏每分钟刷新；其余行为保持 0.17.6。
- **0.17.6**：新增授权信息只读显示；支持按买家编号生成交付包；其余行为保持 0.17.5。
- **0.17.5**：复习口径统一；Q 截面待复习全部显示 / 英语数学交错 / 内部滚动；新增「学习卡」入口。
- **0.17.4**：Q 截面复习到期视图、学习总览 / 英语 / 高数 Base 的 due 公式。
- **0.17.3**：Q 日历专注胶囊 / 面板 / 专注集；计划与实际双行覆盖。
- **0.17.2**：重叠日程并排，按 lane 分栏。
- **0.17.1**：四视图共享 focusDate；日程弹窗打开日笔记。
- **0.17.0**：月 / 日视图、倒数日 / 生日、Q 主题按钮。

## Desktop Pet

Q-Section 的桌面伙伴。当前版本 **1.1.12**。

<img src="assets/desktop-pet.png" width="180" alt="Desktop Pet">

- 四个工作区快捷入口：日常 / 英语 / 高数 / 读书。
- 情绪时间轴：日 / 月视图。
- 形象：设置里切换 Q · 年轮切片师 / 彩虹猫。
- 待机：透镜盖住左眼观察；折臂持尺在胸前小幅画线。
- 行走：左右脚交替。
- 查词 / 翻译：选中英文单词或句子，弹出有道释义或 MyMemory 译文。
- Markdown 生词本：单词可存入指定笔记，默认 `Vocabulary.md`。
- 用欧路查：单词弹窗可打开欧路词典查询；句子译文可复制。
- 欧路生词本（可选）：token 存本机安全存储；支持刷新 / 新建分组，查词时可按次选择。
- 情绪日志路径、工作区名可在插件设置里改；`data.json` 不提交。

### 安装 / 更新

1. 把 `manifest.json`、`main.js`、`styles.css`、`pet.png`、`pet-idle.gif`、`pet-walk.gif`、`pet.gif` 放入 `<vault>/.obsidian/plugins/desktop-pet/`。
2. 重启 Obsidian，在社区插件中启用 Desktop Pet。
3. 更新时替换插件文件，保留 `data.json`。

### 更新记录

- **1.1.12**：单词弹窗新增「用欧路查」官方深链；句子译文可复制。
- **1.1.11**：欧路生词本分组：设置里刷新 / 新建分组，查词弹窗按次选择。
- **1.1.10**：修复查词失败；新增 Markdown 生词本；欧路 token 改存本机安全存储。
- **1.1.9**：新增形象切换：Q · 年轮切片师 / 彩虹猫；切换立即生效并保留 `data.json`。
- **1.1.8**：情绪日志路径、四个工作区名改为设置项；源码不再写死个人路径。
- **1.1.7**：透镜盖眼停留；尺子动作收敛。
- **1.1.6**：两个待机动作交替；透镜 / 折臂持尺。
- **1.1.5**：名称、尺寸、待机 / 行走 GIF。

## 获取

源码与分发包为私有开发。公开介绍：https://q77531.github.io/#plugin

新手教程：https://q77531.github.io/guide.html

购买 / 授权：QQ `3605153474`，或扫码微信好友；微信支付 / 支付宝收款码、完整购买说明见 https://q77531.github.io/#buy

不买也可以加好友聊 Obsidian、拆你的库、问插件问题；加好友不收费。

早鸟学生价（截至 2027-03-01 12:00）：Q-Section 基础版 ¥49 / Desktop Pet ¥9 / 套装 ¥55；之后恢复 ¥69 / ¥19 / ¥79。个人授权，最多 2 台设备，含 1 年更新。

基础版包含 Q-Section 插件 + Starter Vault + 教程；Starter Vault 已预装插件，含 00–09 目录、模板、Bases、路由规则和示例对象。基础版不含 AI skills。Desktop Pet 是可选加购，不在基础版 zip 里；套装 = 基础版 + Desktop Pet。

进阶版预约：基础版 + AI 安全操作层 + 学习 / 内容 / 迁移三个场景包，预约 ¥99 起 / 标准 ¥139；当前只登记意向，不收款，首批满 5 人开始开发。登记方式：加 QQ `3605153474` 或微信好友，发「预约进阶版」+ 库大概多少篇、用的 AI 客户端、最想解决的场景。

更新通过分发包，不自动更新；购买后加入更新名单，更新时保留自己的 `data.json`。

打赏：https://q77531.github.io/#support

也可以在小红书（<a href="https://xhslink.cn/o/8Wc3BM7jurz">主页</a>）/ B站（<a href="https://b23.tv/naQyCbb">空间</a>）/ 公众号「Q的截面」私信联系。

## Repositories

- [Q-Section 介绍站](https://q77531.github.io/) — plugin introduction, updates, and access.
- [Obsidian forum](https://forum.obsidian.md/u/qsection)
