# 虾滑雅思听力题库（XiaHua IELTS Listening）

雅思听力在线练习题库，含 **P1-P4 四个 Part、232 套题目**（高频 / 次高频 / 非高频分级），每套包含音频 + 交互式 HTML 题目 + PDF 原文。支持 **Windows** 和 **macOS（M 芯片 / Intel 芯片）**。

> 📌 **当前题库：232 套**（P1 45 / P2 58 / P3 54 / P4 75）｜最近更新：**2026-12-09**（新增 148–157 共 10 套 · 另发 v1.4 补丁，把 54/67/68/83/100 五套音频升级为 192kbps 高清版）

> ⚠️ **重要提示**
> 本仓库只存放**题库数据**，**不包含程序本体**（Electron 运行时，单文件超 GitHub 100MB 限制无法入库）。
> ✅ **正确用法 = Release 里的程序本体 + 本仓库的最新题库**，两者解压到同一个文件夹即可，见下方第一节。

---

## 📥 一、下载：程序本体 ＋ 最新题库（两块都要）

**① 程序本体**（只有 Release 里有，仓库里放不下）

| 你的电脑 | 下载这个文件 |
|---|---|
| Windows（Win10 / Win11） | `xiahua-listening-win-part1-app.zip` |
| Mac（Apple 芯片 M1/M2/M3/M4） | `xiahua-listening-mac-M-part1-app.zip` |
| Mac（Intel 芯片） | `xiahua-listening-intel-part1-app.zip` |

> 不知道自己 Mac 是什么芯片？点左上角苹果图标 → 关于本机，看「芯片」一栏：写 Apple M1/M2/M3 选 M 版，写 Intel 选 Intel 版。
> 程序本体在 Release **v1.1** 的 Assets 里：**[下载程序本体](https://github.com/ivy11220911-droid/XiaHua-IELTS-Listening/releases/tag/v1.1)**（约 0.4–0.7GB）

**② 题库**（两种方式任选一种）

| 方式 | 适合谁 | 怎么做 |
|---|---|---|
| **A. 直接下载本仓库（推荐，永远最新）** | 全新安装 / 换电脑重装 | 本页绿色 `Code` → `Download ZIP`，解压即得**最新 232 套完整题库**（其中 54/67/68/83/100 五套的高清音频见 v1.4 补丁） |
| **B. 增量补丁** | 软件已装好，只想补新题 | [v1.3 Release](https://github.com/ivy11220911-droid/XiaHua-IELTS-Listening/releases/tag/v1.3) → `xiahua-listening-update-232.zip`（约 85MB）<br>若还想把 5 套低码率音频换成高清版，再下 [v1.4 Release](https://github.com/ivy11220911-droid/XiaHua-IELTS-Listening/releases/tag/v1.4) → `xiahua-listening-audio-upgrade-232.zip`（约 44MB） |

> 💡 为什么分成两块：程序本体（`tools/` 运行时）单个文件 400MB～1.4GB，超过 GitHub 100MB 限制无法入库；而题库每月更新，放在仓库里下载才是最新的。**两个都拿到、解压到同一个文件夹，就能用。**
> 增量补丁**三系统通用**——三个系统的题库目录名完全一致（`IELTS Listening 虾滑`），解压合并即可。

---

## 🚀 二、安装步骤（Windows 与 Mac 通用）

**核心只做一件事：把「程序本体」和「题库」都解压到同一个文件夹里。**

1. 下载属于你系统的 **`part1-app.zip`**（程序本体）
2. 再拿到**题库**：本页 `Code` → `Download ZIP`（方式 A），或下载增量补丁（方式 B）
3. 把两个 zip 都解压到**同一个目录**（Windows 用系统自带或 7-Zip / WinRAR；Mac 双击即可）
4. 解压时如提示**文件夹已存在**，选择**合并 / 覆盖**（不会覆盖你的做题记录）
5. 打开解压出来的 `xiahua-listening-win`（或 `xiahua-listening-mac-M` / `xiahua-listening-mac-intel`）文件夹
6. 启动程序：
   - **Windows**：双击 `xiahua.exe`
   - **Mac**：双击 `xiahua.command`

解压正确时，文件夹里应当同时看到 `tools` 文件夹、启动程序，以及 `IELTS Listening 虾滑` 题库文件夹。

---

## 🍎 三、Mac 用户常见权限问题

若提示「没有权限」「无法打开，来自身份不明的开发者」：

- 先运行同目录下的 `Mac修复权限.command`，再双击 `xiahua.command`
- 或右键点 `xiahua.command` → 打开 → 弹窗中再点「打开」
- 或到 系统设置 → 隐私与安全性 → 点「仍要打开」

---

## ❓ 四、常见问题

**Q：双击没反应 / 闪退？**
A：多半是程序本体和题库没解压到同一个文件夹。请确认 `part1-app.zip` 与题库都已解压合并，且文件夹里同时存在 `tools` 和 `IELTS Listening 虾滑`。

**Q：Mac 提示权限错误？**
A：先运行同目录下的 `Mac修复权限.command`，再双击 `xiahua.command`。

**Q：答题记录存在哪里？**
A：记录保存在**当前浏览器的本地存储**中，不上传服务器。换电脑或清理浏览器数据前，请在软件内点「备份」下载完整备份，之后用「记录 → 更多操作 → 恢复学习记录」导入。

**Q：音频没声音 / PDF 打不开？**
A：请先完整解压再打开，**不要**在压缩包里直接双击运行。

**Q：只下载本仓库代码（ZIP / clone）能用吗？**
A：仓库里有**最新题库**，但没有程序本体（`tools/` 运行时），所以还要到 Release 下载你自己系统的 `part1-app.zip`，两者解压到同一文件夹即可。

**Q：只是想补新题，要重新下整个题库吗？**
A：不用。下 [v1.3 Release](https://github.com/ivy11220911-droid/XiaHua-IELTS-Listening/releases/tag/v1.3) 里的增量补丁（约 85MB），解压后与软件目录**合并**，新题就进去了，旧题和做题记录都保留。

**Q：有几套音频听着有点闷 / 音质偏糊？**
A：那是早期版本的低码率音频。下载 v1.4 的 `xiahua-listening-audio-upgrade-232.zip`（约 44MB），解压合并即可把 54 / 67 / 68 / 83 / 100 这五套换成 192kbps 高清版。

**Q：三个系统的题目数量一样吗？**
A：**完全一样，都是 232 套**，题目内容逐套一致。做题记录与系统无关，换系统不影响使用。

---

## 📁 五、题库结构说明

```
├── IELTS Listening 虾滑/     # 题库本体（232 套）
│   ├── P1/ … P4/             # 按 Part 分级
│   │   └── 高频 / 次高频 / 非高频/
│   │       └── N. P_ 题目名/
│   │           ├── audio.mp3     # 听力音频
│   │           ├── N. xxx.html   # 交互式练习页
│   │           └── N. xxx.pdf    # 题目 PDF（部分篇目源数据即无 PDF）
├── xiahua.command            # macOS 启动脚本
├── Mac修复权限.command        # macOS 权限修复脚本
├── 启动和安装！….docx          # 官方安装与答题说明
└── README.md
```

- `tools/` 目录（Electron 运行时）未纳入仓库，仅存在于 Release 安装包中
- **每道题只属于一个频率档**（高频 / 次高频 / 非高频），不会重复出现在多个档位
- 新增题目放入对应 Part 下**作者标注的频率档**（例：157 在 `P4/高频`、154 在 `P2/次高频`、151 在 `P3/次高频`）

---

## 🚨 六、本地文件丢失了？这样恢复

电脑重装、文件误删、换新电脑都不怕——所有内容都在 GitHub 上，按下面步骤完整恢复：

### 第 1 步：下载程序本体 + 最新题库

1. 打开 **https://github.com/ivy11220911-droid/XiaHua-IELTS-Listening/releases/tag/v1.1** → 下载你自己系统的 `part1-app.zip`
2. 回到仓库主页 → 绿色 `Code` → `Download ZIP`（拿到最新 232 套题库）
3. 两个 zip 全部解压到同一个文件夹（提示合并/覆盖时选「合并」）
4. 双击 `xiahua.exe` / `xiahua.command` 启动 ✅ 恢复完成

> 换电脑后系统变了也没关系：Windows 换 Mac 就下 Mac 的 `part1-app`，题库是同一份，完全一样。

### 第 2 步：恢复学习记录（如果之前备份过）

⚠️ **做题记录存在浏览器本地，不随安装包走。** 想找回历史记录，必须有**之前导出的备份 JSON 文件**：

- 旧电脑还在时：打开软件 →「记录」→ 点「立即完整备份」→ 保存下载的 JSON 文件
- 新电脑恢复：打开软件 →「记录 → 更多操作 → **恢复学习记录**」→ 选择 JSON 文件 → 点「确认恢复」
- 备份文件建议存到**网盘 / U 盘 / 邮箱**，不要只放桌面
- 没有备份文件时，历史记录无法找回；但题库内容不受影响，可以重新开始练习

### 第 3 步：收藏链接，避免下次再丢

把这两个地址存进浏览器书签或微信收藏，以后任何设备都能随时重新下载：

- 仓库主页：**https://github.com/ivy11220911-droid/XiaHua-IELTS-Listening**
- 下载页：**https://github.com/ivy11220911-droid/XiaHua-IELTS-Listening/releases/latest**

---

## 🆕 七、更新记录

| 日期 | 题库套数 | 更新内容 |
|------|---------|----------|
| 2026-12-09 | **232 套** | **音频升级**：54 P3 Chumbe Nature Reserve、67 P4 The Evolution and Cultivation of Vegetables、68 P1 Bicycle Rental Form、83 P1 Weekend travel break in Velleya、100 P1 Fruit-picking part-time job 五套音频换成 **192kbps 高清版**（原为 47–96kbps，题目与答案不变）。高清音频以补丁 `xiahua-listening-audio-upgrade-232.zip`（v1.4，约 44MB）提供，解压合并即完成升级。 |
| 2026-12-09 | **232 套** | 新增 10 套真题：**148 P1 Sunshine Activity Holidays**（P1/高频）、**149 P4 Chain Stores in the UK**（P4/高频）、**150 P1 Australian Overseas Relocation Agency**（P1/高频）、**151 P3 University Open Day**（P3/次高频）、**152 P1 Bakewell Travel**（P1/次高频）、**153 P4 Laughter**（P4/高频）、**154 P2 Island View Estate**（P2/次高频）、**155 P4 Maori Arts and Design**（P4/高频）、**156 P2 Bike Purchase**（P2/高频）、**157 P4 History of Paint**（P4/高频）。**222 → 232 套**（P1 45 / P2 58 / P3 54 / P4 75），原有题目一套未删。增量补丁同步发布为 v1.3。 |
| 2026-11-17 | 222 套 | 新增 3 套真题：**145 P1 Request for Commercial Lease**（P1/非高频）、**146 P3 Career Mentoring Programme**（P3/次高频）、**147 P3 Survey on Music Students**（P3/高频）。题库 **219 → 222 套**，原有题目一套未删。安装包同步更新为 v1.2。 |
| 2026-10-30 | 219 套 | 题库去重，同一题不再出现在多个频率档；三系统题量统一为 219 套。 |

---

## 📄 八、许可

题目材料仅用于个人备考学习，请勿商用。
