---
layout: default
title: "用 GPT-6.3 Astra 做了个游戏库：426 款游戏，每天自动更新"
description: "GPT-6.3 Astra · 开源项目实战"
---

# 用 GPT-6.3 Astra 做了个游戏库：426 款游戏，每天自动更新

> **GPT-6.3 Astra · 开源项目实战**
>
> 一个仓库，把散落在全网、由 GPT-6.3 Astra 做出来的游戏收拢到一起：**426 款游戏、每天自动同步、点开就能玩**。本文从仓库结构、10 款精选游戏实测、同步机制到上手方式，带你完整逛一遍这个项目。

- 🌐 **在线试玩**：[https://playgamer.headbop.live/](https://playgamer.headbop.live/)
- ⭐ **看 GitHub**：[https://github.com/chloemflowers/awesome-gpt-6.3-astra-game](https://github.com/chloemflowers/awesome-gpt-6.3-astra-game)
- 📂 **游戏目录**：[directory/index.html](https://github.com/chloemflowers/awesome-gpt-6.3-astra-game/tree/main/directory)

---

## 一、这个仓库是什么

[`chloemflowers/awesome-gpt-6.3-astra-game`](https://github.com/chloemflowers/awesome-gpt-6.3-astra-game) 不是一个普通的链接合集，而是一个**会自动更新的 Astra 游戏基础设施**。它把三件事放在同一个仓库里：

| 仓库位置 | 里面是什么 | 怎么用 |
| :--- | :--- | :--- |
| `directory/` | 每日重建的游戏目录，含 `directory.json` 与可视化门户 `index.html` | 按来源筛选 426 款游戏，点标题直接跳到可玩页 |
| `games/` | 168 款自包含单文件 HTML 游戏 | 下载后双击，飞行模式也能玩 |
| `scripts/` | 多源抓取与目录生成脚本 | 想复刻同步机制，直接看这里 |
| `.github/workflows/` | 每天定时跑的 Actions 配置 | 自动同步、自动提交，无需手动维护 |
| `01-` ~ `05-` 五个提示词总库 | 45 个提示词仓库按主题重组 | 想自己复刻游戏，先来这里找玩法模板 |

换句话说：**目录负责发现游戏，离线存档负责收藏游戏，提示词库负责教你怎么做游戏。**

---

## 二、426 款游戏是怎么攒出来的

同步脚本会从公开社区清单与游戏站点读取数据，提取游戏名、可玩 URL、作者与出处，再按规范化 URL 去重。最新一次同步的原始记录是 **575 条**，去重后得到 **426 款**。

> 📊 **数据口径**：去重键为规范化 URL（小写 host、去 `utm_` / `ref` 参数、去尾斜杠）。完整数据见 [`directory/directory.json`](https://github.com/chloemflowers/awesome-gpt-6.3-astra-game/blob/main/directory/directory.json)。
>
> ✅ **当前状态**：最新提交为 `auto: sync multi-upstream game list (total 426 games)`，目录与门户页已同步更新。

---

## 三、10 款精选游戏实测：Astra 到底能做出什么

从 426 款里挑出 **10 款**画面和完成度突出的作品。游戏名均可点击直达网站内页或可玩页，先看速览，再逐款展开：

| # | 游戏（点击直达） | 类型 | 一句话亮点 |
| :---: | :--- | :--- | :--- |
| 1 | [Aftershock](https://www.spawn.co/@mattshumer/aftershock) | 3D 破坏沙盒 | 一句话生成的拆楼游戏，物理破坏 + 多人联机 |
| 2 | [Skyfray](https://playgamer.headbop.live/game/skyfray/) | 奇幻滑翔 | 彩色滑翔翼飞越云海小镇 |
| 3 | [Pixel Tennis](https://playgamer.headbop.live/game/pixel-tennis/) | 体育 / 双画风 | 同一场比赛，3D 与 16-bit 像素风对照 |
| 4 | [Keyboard Skies](https://playgamer.headbop.live/game/keyboard-skies/) | 平台跳跃 | 兔子主角 + 森林关卡，轻量但机制完整 |
| 5 | [Starglade Astra](https://playgamer.headbop.live/game/starglade-astra/) | 太空战斗 | Aster Reach 上空的俯冲激战 |
| 6 | [Brochero](https://playgamer.headbop.live/game/brochero/) | 叙事冒险 | 带着村民翻山越岭的阿根廷乡村故事 |
| 7 | [OpenShanshui](https://flowith-ai.github.io/OpenShanshui/examples/web/) | 水墨山水 | 用代码搭出的云海群峰，东方美学拉满 |
| 8 | [Aurora Atelier](https://thefuturrjfhejh.github.io/aurora-atelier/Aurora.html?v=51) | 开放世界赛车 | 雨夜小镇街道，车灯与湿路面反光 |
| 9 | [Stay Tuned](https://playgamer.headbop.live/game/stay-tuned/) | Backrooms 恐怖 | 黄色走廊 + 手绘怪脸，录像机视角 |
| 10 | [SKYRIFT](https://immike.github.io/SKYRIFT/) | 浮空岛冒险 | 低多边形空中遗迹，技能栏与 Boss 战齐备 |

### 🎮 1. Aftershock：一句话做出的拆楼游戏

🔗 **内页 / 试玩**：[https://www.spawn.co/@mattshumer/aftershock](https://www.spawn.co/@mattshumer/aftershock)

![Aftershock 拆楼游戏画面](https://upload.maynor1024.live/file/astra-game-featured/1797672726176_aftershock.jpg)

被广泛传播的代表作——**一句提示词做出来的城市破坏游戏**。画面里整栋大楼从中间崩塌、碎石与烟尘四散，还支持 DEMOLITION / ZOMBIES 两种模式、多人联机和速通排行榜。这个案例几乎成了"one-shot 游戏"的标杆：模型写的不是演示动画，而是真能操作的 3D 破坏物理。

### 🎮 2. Skyfray：滑翔翼飞越东方小镇

🔗 **PlayGamer 内页**：[https://playgamer.headbop.live/game/skyfray/](https://playgamer.headbop.live/game/skyfray/)

![Skyfray 滑翔飞行画面](https://upload.maynor1024.live/file/astra-game-featured/1797672740479_skyfray.webp)

一款奇幻滑翔游戏。画面中角色撑着彩色滑翔翼掠过一座悬浮在群山云海间的东方风格小镇——宝塔、飞瀑、风车、漫山秋色尽收眼底。它展示了 Astra 在**大规模 3D 场景搭建与美术风格统一**上的能力：整张地图的色调、建筑语言、植被分布都协调一致，不像拼接出来的 demo。

### 🎮 3. Pixel Tennis：3D 与 16-bit 双画风网球

🔗 **PlayGamer 内页**：[https://playgamer.headbop.live/game/pixel-tennis/](https://playgamer.headbop.live/game/pixel-tennis/)

![Pixel Tennis 双画风网球场](https://upload.maynor1024.live/file/astra-game-featured/1797672741420_pixel-tennis.jpg)

同一款网球游戏、两种画风对照：**一边是平滑 3D、一边是 16-bit 像素风**。猫耳与女仆装角色在椰树海滩球场上对打，还有 40-30 的比分牌、击球特效。这类"双版本对照"作品很能说明 Astra 的代码控制力——它是按提示词精确切换渲染风格，而不是随机生成。

### 🎮 4. Keyboard Skies：兔子跳台冒险

🔗 **PlayGamer 内页**：[https://playgamer.headbop.live/game/keyboard-skies/](https://playgamer.headbop.live/game/keyboard-skies/)

![Keyboard Skies 森林关卡](https://upload.maynor1024.live/file/astra-game-featured/1797672729705_keyboard-skies.jpg)

一款键盘操作的平台跳跃游戏，主角是一只小兔子，画面是森林系卡通风格。它代表的是数量最多的一类 Astra 作品——**轻量、即开即玩、机制完整**的街机小品。别看体量小，关卡设计、操作手感、失败重来流程一应俱全。

### 🎮 5. Starglade Astra：太空俯冲战斗

🔗 **PlayGamer 内页**：[https://playgamer.headbop.live/game/starglade-astra/](https://playgamer.headbop.live/game/starglade-astra/)

![Starglade 太空战斗画面](https://upload.maynor1024.live/file/astra-game-featured/1797672752002_starglade.jpg)

太空题材的俯冲战斗游戏，画面是 Aster Reach 上空的一场激战。舰船、光效、星空层次分明，属于"3D + 战斗"这一类对渲染和交互要求更高的作品。

### 🎮 6. Brochero：翻山越岭的村庄冒险

🔗 **PlayGamer 内页**：[https://playgamer.headbop.live/game/brochero/](https://playgamer.headbop.live/game/brochero/)

![Brochero 山村冒险画面](https://upload.maynor1024.live/file/astra-game-featured/1797672733416_brochero.jpg)

以阿根廷乡村为背景的叙事冒险游戏，玩家带着村民穿越山谷。它代表了 Astra 做**有故事、有地域氛围**作品的能力——不只是炫技的特效，而是有角色、有场景叙事的完整体验。

### 🎮 7. OpenShanshui：代码写出来的水墨山水

🔗 **内页 / 试玩**：[https://flowith-ai.github.io/OpenShanshui/examples/web/](https://flowith-ai.github.io/OpenShanshui/examples/web/)

![OpenShanshui 水墨山水画面](https://upload.maynor1024.live/file/astra-game-featured/1797675764819_openshanshui.jpg)

一片浮在云海上的青绿山水：远近错落的峰峦、若隐若现的松树与飞瀑，全部由代码生成。它证明 Astra 不只是会做"炫技 3D"，也能把**中国传统水墨的留白、层次与雾气**转成可交互的网页场景，审美表达相当完整。

### 🎮 8. Aurora Atelier：雨夜小镇开放世界赛车

🔗 **内页 / 试玩**：[https://thefuturrjfhejh.github.io/aurora-atelier/Aurora.html?v=51](https://thefuturrjfhejh.github.io/aurora-atelier/Aurora.html?v=51)

![Aurora Atelier 夜景赛车画面](https://upload.maynor1024.live/file/astra-game-featured/1797675765969_aurora-atelier.jpg)

夜幕下的欧洲小镇，雨后路面映着路灯与车窗灯带，玩家驾驶跑车穿过广场和街巷。它展示了 Astra 在**开放世界场景、动态光照与驾驶手感**上的综合能力——不是静态壁纸，而是能开着车到处跑的完整 3D 场景。

### 🎮 9. Stay Tuned：Backrooms 恐怖探险

🔗 **PlayGamer 内页**：[https://playgamer.headbop.live/game/stay-tuned/](https://playgamer.headbop.live/game/stay-tuned/)

![Stay Tuned 恐怖游戏画面](https://upload.maynor1024.live/file/astra-game-featured/1797675777367_stay-tuned.jpg)

黄色灯光走廊、斑驳墙面、录像机 REC 标记，再配上一张手绘风格的诡异笑脸——典型的 Backrooms 恐怖氛围。它靠**环境叙事和压迫感**取胜，说明 Astra 也能做"不靠大场面、靠气氛吓人"的小品。

### 🎮 10. SKYRIFT：浮空群岛动作冒险

🔗 **内页 / 试玩**：[https://immike.github.io/SKYRIFT/](https://immike.github.io/SKYRIFT/)

![SKYRIFT 浮空岛冒险画面](https://upload.maynor1024.live/file/astra-game-featured/1797675767533_skyrift.jpg)

低多边形风格的沙漠浮空岛，主角披着橙色斗篷，画面里有技能栏、Boss 血条、计时器和"Find the sky gate"任务提示。宝箱、敌人、技能切换一应俱全，属于**完成度很高的动作 RPG 小品**，不是只有画面的 demo。

> ✅ **共同点**：这 10 款都是**真能打开游玩的社区作品**，不是截图预览、不是空链接。每款下方都附了网站内页或可玩直链（均已验证可打开）。配图为各作品的官方展示图与实机画面，来自社区站点与项目收录。

---

## 四、目录怎么维护：GitHub Actions 每天自动跑

![GitHub 仓库](https://upload.maynor1024.live/file/astra-game-directory/1797670729665_04-github-repo.png)

仓库的核心机制在 `.github/workflows/auto-collect.yml` 和 `scripts/sync_upstream.py`：

- **触发**：cron `0 16 * * *`，即**北京时间每天 00:00**，也支持 Actions 页面手动触发
- **抓取**：从公开来源读取 JSON / Markdown / HTML 等结构化数据
- **解析**：提取游戏名、可玩 URL、作者、出处、分类
- **去重**：按规范化 URL（小写 host、去 utm/ref 参数、去尾斜杠）合并
- **产出**：重建 `directory/directory.json` + `directory/index.html` 门户页
- **提交**：只有内容真变化才自动 commit / push

> ✅ **实测正常**：最新一次手动触发已成功完成，日志显示 `575 条原始记录 → 去重后 426 款`，并自动提交 `auto: sync multi-upstream game list (total 426 games)`。此前原账号因账单被 GitHub 锁定导致 Actions 无法启动的问题，已通过迁移到 `chloemflowers` 账号解决。

---

## 五、仓库里还有什么：提示词总库与离线游戏

游戏之外，仓库还把 xianyu110 名下 **45 个提示词仓库**按主题重组成 5 大分类，内容保留原文、逐条标注出处：

| 分类 | 文件 |
| :--- | :--- |
| 对话与角色提示词 | `01-chat-prompts.md` |
| AI 图像生成提示词 | `02-image-prompts.md` |
| AI 视频生成提示词 | `03-video-prompts.md` |
| 大模型专属玩法与案例 | `04-model-playbooks.md` |
| 工具与资源 | `05-tools-resources.md` |

想复刻某款游戏，可以先来这里找对应的玩法模板和 Prompt 原文。

> 💾 另外，`games/` 目录还保留了 **168 款自包含单文件 HTML 游戏**，零外部依赖，下载后双击即可离线运行——这部分是历史存档，适合收藏和飞行模式下玩。

---

## 六、怎么上手：5 种玩法

1. **只想玩**：打开 [PlayGamer](https://playgamer.headbop.live/)，按类型挑一款点 Play；或者直接点本文第三节 10 款精选的游戏名直达内页。
2. **想看全量清单**：打开仓库的 [`directory/index.html`](https://github.com/chloemflowers/awesome-gpt-6.3-astra-game/tree/main/directory)，按来源筛选 426 款游戏。
3. **想离线玩**：去 GitHub 仓库 Clone，进 `games/` 目录双击 HTML，飞行模式也能玩。
4. **想学怎么做**：翻提示词总库的 `01-` 到 `05-` 五个分类文件，照着 Playbooks 复刻。
5. **想投稿自己的游戏**：在 PlayGamer 点 "Submit a game" 提交链接，或到仓库提 issue。

---

## 相关链接

| 平台 | 链接 |
| :--- | :--- |
| **PlayGamer 在线试玩** | https://playgamer.headbop.live/ |
| **PlayGamer · Astra 游戏专区** | https://playgamer.headbop.live/model/gpt-6.3-astra-games/ |
| **GitHub 仓库** | https://github.com/chloemflowers/awesome-gpt-6.3-astra-game |
| **游戏目录 JSON** | https://github.com/chloemflowers/awesome-gpt-6.3-astra-game/blob/main/directory/directory.json |

---

*本文所有游戏截图均来自各作品官方展示图与实机画面 · 项目整理于 2026-12-19*
