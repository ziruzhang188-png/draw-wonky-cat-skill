# Draw Wonky Cat

把真实猫咪照片转换成保留毛色、姿势与神态的抽象丑萌手绘插画。

它不仅会“套滤镜”，还会先识别照片里的真实猫咪，处理杂乱背景、人物遮挡、背身、埋脸和多个猫形干扰物，再使用粗细不稳定的数码笔刷进行约 40% 写实、60% 抽象的重画。

## 一句话安装到 Codex

把下面这句话发送给 Codex：

```text
请安装这个 Skill：https://github.com/ziruzhang188-png/draw-wonky-cat-skill/tree/main/skills/draw-wonky-cat
```

安装完成后，在下一条消息中上传猫咪照片并说：

```text
使用 $draw-wonky-cat 把这张猫咪照片画成抽象丑萌手绘。
```

## 命令行一键安装

Windows PowerShell：

```powershell
python "$env:USERPROFILE\.codex\skills\.system\skill-installer\scripts\install-skill-from-github.py" --repo ziruzhang188-png/draw-wonky-cat-skill --path skills/draw-wonky-cat
```

macOS / Linux：

```bash
python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py --repo ziruzhang188-png/draw-wonky-cat-skill --path skills/draw-wonky-cat
```

Skill 会被安装到 `~/.codex/skills/draw-wonky-cat`，并在下一轮对话中可用。如果同名目录已经存在，安装器会停止，避免覆盖用户文件。

## 能做什么

- 锁定照片中的真实猫咪，排除人、家具、玩偶、印花、倒影和杂乱背景。
- 保留真实毛色分布、姿势、朝向、尾巴与关键互动关系。
- 面对埋脸、背身或遮挡时，不擅自补出眼睛、鼻子、嘴或四肢。
- 默认采用粗细不稳定数码笔刷，以及 40% 写实 / 60% 抽象的丑萌比例。
- 根据嘴、爪和姿势增加一个克制的小道具笑点。
- 自动变化背景底色、布局和装饰，不固定为黄色波点模板。
- 可选柔和写实、极端抽象、数码水墨、粗糙蜡笔和轻铅笔等模式。

## 使用示例

```text
使用 $draw-wonky-cat 处理这张照片。保留三花毛色和埋头姿势，不要补脸；用默认 40/60 抽象比例，背景不要黄色和圆点。
```

```text
使用 $draw-wonky-cat 把这只橘猫画得又困又不耐烦，背景用雾蓝色块和不规则小星星。
```

```text
使用 $draw-wonky-cat 画成透明背景贴纸。
```

## 背景变化系统

非透明输出会分别选择：

1. 与猫毛有反差的柔和底色；
2. 云雾留白、角落水洗、柔软椭圆、双色拼接、地面色块、笔刷窗口或大面积纸白等布局；
3. 短线、豆形、星星、糖果、爪印、气泡、纸屑方块或动态线中的一种主装饰。

系统会避免连续作品重复相同组合。黄色加圆点仍然可以出现，但不再是固定默认。

## 项目结构

```text
skills/draw-wonky-cat/
├── SKILL.md
├── agents/openai.yaml
└── references/
    ├── background-system.md
    ├── prompt-recipes.md
    ├── style-spec.md
    └── subject-isolation.md
```

## 说明

本 Skill 提炼的是通用视觉规律，例如稚拙粗笔、夸张结构、简化五官和数码水墨质感；它不要求、也不承诺精确复制任何在世画师的个人风格。请只上传你有权使用的照片。

## License

[MIT](LICENSE)
