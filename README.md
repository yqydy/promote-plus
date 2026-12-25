# promote-plus · 光影与交互提示词写作

用 Codex 技能 `$visual-prompt-writer` 把一句想法、参考图或草稿写成可直接复制的中文提示词。适合照片、短片分镜、3D 交互网页和模型测评题。想学写法时，在需求后加一句「教我怎么写」。

## 安装

在 Codex 对话框中发送下面这句话。

```text
请用 $skill-installer 安装 GitHub 仓库 yqydy/promote-plus 中的 skills/visual-prompt-writer 技能。
```

也可以下载仓库，把 [visual-prompt-writer](skills/visual-prompt-writer) 整个文件夹复制到 `~/.codex/skills/`。Windows 默认路径为 `%USERPROFILE%\.codex\skills\visual-prompt-writer\SKILL.md`。如果设置了 `CODEX_HOME`，使用它下面的 `skills` 目录。已有同名技能时，先保留自己的题库，避免覆盖。

安装后重启 Codex，打开新对话，输入 `$visual-prompt-writer`。下面的示例都可以直接粘贴到对话框。

## 第一次使用

```text
$visual-prompt-writer 江南雨后的修表摊，8 秒，一个固定镜头，不露脸。先写完整视频提示词，再教我怎么写。
```

你会得到一段能直接交给视频模型的描述，以及一段写法解释。例如下面这段原创示范。

> 江南老街，雨刚停。摄影机固定在修表摊的木檐下，斜俯拍一枚银壳机械表。画面只收进双手、袖口和桌面，表镜里也看不到人脸。
>
> 0–2 秒，左手扶稳表壳，秒针停在十二点。檐水落进画外的铁桶。
>
> 2–5 秒，右手把拉出的表冠轻轻按回去。咔哒一声，秒针开始向前扫动。
>
> 5–8 秒，双手慢慢退出画面。表留在原地，滴答声从零星的檐水声里透出来。全程不移动机位、不变焦、不切镜，只留现场声。

固定机位下，表冠按回去、秒针开始走，这两个动作就能交代事情的来龙去脉。最后让手退出画面，给观众时间看清结果。只想拿成稿时，把最后一句需求换成「只输出提示词」。

## 按场景使用

### 单张图片

```text
$visual-prompt-writer 写一张竖幅 4:5 的夏日茶馆照片。隔着竹帘拍一位老人倒茶，焦点在壶嘴和杯沿。只给可复制的中文提示词。
```

### 参考图与分镜

先把参考图附在同一条消息里，再说明各张图负责什么。

```text
$visual-prompt-writer 写一支 15 秒、5 个镜头的雪山旅拍短片。图一固定人物和衣着，图二只参考构图。标出每镜起止时间、机位和动作，全程风从左往右吹。
```

后续可以只改一镜。

```text
只改第三镜，人物转身时先看向画外，再抬手扶帽檐。保留原时长，接上第四镜的姿势。
```

### 交互网页与模型测评

```text
$visual-prompt-writer 把「雨夜街角的微缩便利店」写成一道 Three.js 测评题。拖动能环绕查看，关灯后水洼倒影也要变。给三个能实际操作的验收动作，只写题面。
```

### 按编号学写法

```text
$visual-prompt-writer 参考 V02-14 的指尖动作和 Q30 的局部形变，帮我写一个手指轻按纸灯笼的 5 秒镜头，再给我一句填空练习。
```

### 优化已有草稿

```text
$visual-prompt-writer 润色下面的草稿，保持原来的场景、时长和人物。把「治愈」换成能看见的细节，控制在 150 字以内。

原稿：海边的旧书店，一个人在窗边看书。风吹进来，很治愈。10 秒。
```

## 写作参考与题库

| 编号 | 内容 | 条目 |
| --- | --- | ---: |
| V | [视频分镜与版本](skills/visual-prompt-writer/references/visual-index.md#视频分镜) | 72 |
| I | [图片构图](skills/visual-prompt-writer/references/visual-index.md#图片构图) | 83 |
| L | [短剧画布](skills/visual-prompt-writer/references/visual-index.md#短剧画布) | 44 |
| Q | [测评题面写法](skills/visual-prompt-writer/references/index.md) | 52 |

公开版包含 **251 条索引**、写法归纳和原创示范。可直接阅读 [照片与短片的同题对照](skills/visual-prompt-writer/references/camera.md) 或 [同一个想法的三种篇幅](skills/visual-prompt-writer/references/practice.md)。写新稿、改稿和学习写法均无需额外素材。

索引参考白浪（White Lang）的《White Lang 技能分享》、相关 LibTV 画布及《情报马测评题目合集》。第三方提示词全文、原始附件和个人研习册没有随仓库发布。仓库的 [MIT 许可证](LICENSE) 不授予第三方材料的使用权。

如需按编号查阅自己已有的原文，可把有权使用的文本放在**本机已安装的技能目录**中。影像类保留完整编号，如 `references/visual/V02-14.txt`。测评题去掉 Q 前缀，如 `references/originals/30.txt`。没有对应文件时，技能会依据索引说明写法，并区分原创示范与原文。
