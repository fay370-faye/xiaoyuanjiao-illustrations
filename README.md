# 小圆椒正文配图

用原创的**亲切型小圆椒**，为公众号、医学科普、科研教学和书稿制作手绘解释插图及完整配图版文章。

角色通过核对资料、比较记录、标记边界、拦住错误步骤等动作解释关键关系，不只是站在文字旁边举牌。

![亲切型小圆椒角色母图](assets/character-master.png)

## 默认角色

- 红橙色、短胖圆润的小甜椒，底缘轻微分瓣，顶部短绿色弯椒柄。
- 黑点眼睛、短弧眉、温和微笑，细黑线手脚。
- 默认无衣服、白大褂、听诊器、头发或性别化装扮。
- 纯白背景、清晰黑色手绘线，少量蓝色核对与砖红风险批注。

正文插图默认16∶9横版，保留充分留白；每张图解释一个关键转折。角色设定图可按任务采用近景构图。

## 安装到 Codex

将本仓库克隆到本机技能目录：

```bash
git clone https://github.com/fay370-faye/xiaoyuanjiao-illustrations.git ~/.codex/skills/xiaoyuanjiao-illustrations
```

也可以点击 **Code → Download ZIP**，解压后将包含 `SKILL.md` 的目录命名为 `xiaoyuanjiao-illustrations`，放入 `~/.codex/skills/`。若技能目录已存在，可先在其他目录查看本仓库，再自行选择更新方式。

随后在新的对话或回合中调用。自定义 `CODEX_HOME` 时，技能目录为 `$CODEX_HOME/skills/`。

## 调用示例

```text
用 $xiaoyuanjiao-illustrations 给这篇公众号文章配图，
使用亲切型小圆椒，整理成带图注和参考文献的完整配图版文章。
```

```text
用 $xiaoyuanjiao-illustrations 解释这段文字里最容易误判的一步。
保持白底、细黑手绘线、少量批注，一张图只讲一个关系。
```

用户要求图片时，技能调用当前环境可用的图像生成工具，交付PNG。要求“配图版文章”时，还会整理插入图片与图注的文章副本。没有绘图工具时，只能提供分镜与提示词，不会声称已经生成图片。

## 内容边界

角色与插图用于解释已提供或已核实的内容，不自行增加临床诊断、剂量、阈值、样本量或文献。手绘示意不能替代真实临床影像、原始记录或精确统计图。

## 目录

```text
SKILL.md                     技能入口
agents/openai.yaml           界面名称与默认调用提示
assets/character-master.png  唯一角色母图
references/character.md      造型与表情规范
references/composition.md    关系与动作构图
references/render.md         生成、复核与交付
references/origin.md         来源及角色选择说明
```

## 来源

本技能是独立的角色衍生版本，参考了 [hebaodan-illustrations](https://github.com/dandanzhangnihao/hebaodan-illustrations) 用角色动作解释正文关系的工作流。操作说明已重新编写，本仓库不包含原版荷包蛋插图。

小圆椒角色母图使用AI图像生成工具制作。详细来源与角色规范见 [references/origin.md](references/origin.md)。
