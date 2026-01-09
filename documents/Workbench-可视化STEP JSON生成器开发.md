**项目背景**：Ditto 项目的中间产物，旨在通过 Web 可视化手段，将复杂的 ASR（语音识别）数据与 STEP 剧本协议进行高速绑定与二次加工。



# 用户的整体操作流程：

1. 上传音频和打点json文件

2. 添加Slide：dombox，并输入box中的tokens（例子中的box1和box2）

3. 添加Actions

   1. 选择utterances（来自json文件）

   2. 选择tokens（来自预览框中的box里的tokens）

   3. 选择action\_type和sync\_type

   4. 添加到json

4. 导出json

# 顶部-文件加载与元数据管理

顶部一栏用于文件加载

上传文件，显示已经加载的文件，删除或更换文件

可以加载的文件：音频文件、打点Json文件

导出Json

拼接所有的metadata、resource、metadata、timeline到一个完整的json中，点击导出，将下载json文件

* **素材加载**：

  * **音频文件**：支持 `.mp3`, `.wav`。加载后激活底部播放控制，显示当前时间（初始00:00）和总时间。

  * **ASR Json**：支持火山引擎标准打点格式。加载后触发 **“一键转为 STEP”** 预填充逻辑。

* **状态显示**：显示当前加载的文件名、总时长、Slide 总数。

* **导出中心**：

  * **数据聚合**：实时校验 `slides` 与 `timeline` 的 ID 引用关系。

  * **文件下载**：点击导出，生成并下载符合 STEP 2.0 规范的序列化 JSON 文件。

# 中左-Slide / Box 内容编辑区

用于预览和编辑Slide和DOM BOX

Slide操作：添加，删除，切换

Slide中的DOM BOX操作：添加Slide时 默认有1个box

添加Box，选中Box，修改boxid，删除box，选择box中的token

token操作，选中1个，选中多个（点击选中头，Shift点击选中尾）

此模块负责协议中Slide部分的的静态结构，采用 **树状层级视图** 与 **画布预览** 结合的方式。

* **Slide 管理**：

  * 支持 Slide 的增删改查及排序。

  * Slide 切换时，右侧 Action 列表同步过滤该 Slide 下的动作。

* **DOM Box 操作**：

  * **自动生成**：自动生成2个空的DOM BOX（一个作为标题，一个作为正文）

  * 默认布局：类似PPT的「标题与正文」样式

  * DOM Box内容输入：选中DOM Box后，可以在下方的输入框中输入或修改DOM Box中的内容，修改后，会重新切分Token和token\_id

  * **手动微调**：支持删除文本款，或通过拖拽改变文本框的位置。

* **Token 交互 (核心)**：

  * **展示**：将 `content` 拆解为独立的 Token 标签。

  * **选择逻辑**：

    * **单选**：点击 Token 切换选中状态。

    * **范围选择 (高速模式)**：点击第一个 Token，按住 拖动到最后一个 Token，自动选中中间所有 ID。

# 中右-Action选择和Json预览

此模块负责将“静态 Token”转化为“动态行为”。

## Action选择：

## Sync\_mode选择

#### Sync Mode (同步模式) 说明

* **`karaoke`**: **卡拉OK模式**。必须提供 `utterances` 数组。渲染引擎会根据 utterances 的时间戳，精确地在每个 Token 上触发动画（如逐字变色）。

* **`linear`**: **线性模式**。不需要 `utterances`。渲染引擎会计算从 `start` 到 `end` 的时长，线性地过渡动画（如从 Token A 平滑画线到 Token B）。

* **`instant`**: **瞬时模式**。动作在 `start` 时间点立即完成，无过渡动画。

## Json实时看板

选择好utterance、token、actiontype和syncmode后，方可点击添加，将生成好的json添加到对应的slide上

实时看板上展示当前选中 Action 的实时代码片段，确保开发者对数据格式有直观把控。

# 底部-音频对齐/utterance选择

读取utterance的json文件，文件里的每一句是一行，一行中按照汉字/单词切分，选中1个，选中多个（点击选中头，Shift点击选中尾）

显示每一句的开始和结束时间

音频预览，可以播放/暂停，播放时对应的utterance会高亮

每个 Utterance 被拆解为独立的单词或汉字。

**点击** 某个单词 = 选中该单词。

**点击+拖拽** = 选中两个单词之间的**所有单词**（跨行也能连选）。

选中的单词会变成高亮的样式。

# 关键逻辑补充

### &#x20;ID 生成策略

* `Slide ID`: `s1`, `s2` ...

* `Box ID`: `s1b1`, `s1b2` ...

* `Token ID`: `s1b1w1`, `s1b1w2` ... (其中 `w` 代表 word，`c` 代表 character)

### 3.3 状态管理要求 (React/Vue)

* 需要维护一个全局的 `activeState`：包含当前选中的 Slide、选中的 Box、正在编辑的 Action 以及选中的 Token 集合。

* 所有编辑操作应支持 `Undo / Redo` (撤销/重做)，防止误删复杂的时间轴数据。

# 举例：讲解纳瓦尔宝典

## **逐字稿**

Hello everyone, welcome to Naval's Code. 我是你的语言领航员。 今天我们开启一个特别的系列，用产品经理的视角，去 Hack 一下《纳瓦尔宝典》。 我知道很多朋友现在可能正开车在路上，或者在挤地铁。没关系，把手机扔在一边，当作播客来听。我们会逐段拆解 Naval 关于‘财富’的源代码。 如果你稍后有空看视频，你会看到我在屏幕上的实时标注和思维导图。 Alright, let's dive in. 今天的第一章：Understand How Wealth is Created. I like to think that if I lost all my money and you dropped me on a random street in any English-speaking country, within five or ten years I’d be wealthy again because it’s just a skillset I’ve developed that anyone can develop. 好，我们停在这里。 第一句话就非常炸裂。Naval 说如果，If ，I lost all my money我丢了我所有的钱，and，并且你把我drop扔on a random street in any English-speaking country，他还挺客气你看他至少要求还得是个English-speaking country，看来比起学语言Naval还是觉得赚钱更容易，五到十年间，他就会be wealthy again，那为什么呢？because it’s just a skillset大家注意这个词。在传统的英语课里，老师会告诉你这是‘技能组合’。但在我们的语境里，我希望你把它理解为你的 Tech Stack。 这就好比你是一个全栈工程师，即便你电脑丢了、代码库没了，但你脑子里的逻辑架构、算法思维还在。只要给你一台新电脑，你就能重构整个系统。 后面这句：that anyone can develop。 这不仅仅是‘人人皆可学会’的意思。作为PM，你要看到这背后的开源精神。Naval 在暗示：这就好像财富是一套开源代码，文档就在那儿

## **Slide上的文字是：**

**box1:**

Understand How Wealth is Created

**box2：**

I like to think that if I lost all my money and you dropped me on a random street in any English-speaking country, within five or ten years I’d be wealthy again because it’s just a skillset I’ve developed that anyone can develop.&#x20;

## **要绑定的动作（标注了序号的）：**

| 动作序号 | 说明                  | 语音说                                                                                                                                                                                                                                   | 动作对象                                                                                                                                                                                                                                       | 动作类型             |
| ---- | ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------- |
|      | 开场白                 | Hello everyone, welcome to Naval's Code. 我是你的语言领航员。 今天我们开启一个特别的系列，用产品经理的视角，去 Hack 一下《纳瓦尔宝典》。 我知道很多朋友现在可能正开车在路上，或者在挤地铁。没关系，把手机扔在一边，当作播客来听。我们会逐段拆解 Naval 关于‘财富’的源代码。 如果你稍后有空看视频，你会看到我在屏幕上的实时标注和思维导图。 Alright, let's dive in. 今天的第一章：    | 无                                                                                                                                                                                                                                          |                  |
| 1    | 朗读标题逐词高亮            | Understand How Wealth is Created                                                                                                                                                                                                      | box1Understand How Wealth is Created                                                                                                                                                                                                       | highlight\_each  |
| 2    | 朗读正文逐词高亮            | I like to think that if I lost all my money and you dropped me on a random street in any English-speaking country, within five or ten years I’d be wealthy again because it’s just a skillset I’ve developed that anyone can develop. | box2I like to think that if I lost all my money and you dropped me on a random street in any English-speaking country, within five or ten years I’d be wealthy again because it’s just a skillset I’ve developed that anyone can develop.  | highlight\_each  |
|      | 讲解                  | 好，我们停在这里。 第一句话就非常炸裂。Naval 说如果                                                                                                                                                                                                         |                                                                                                                                                                                                                                            |                  |
| 3    | 圈画单词                | If                                                                                                                                                                                                                                    | If                                                                                                                                                                                                                                         | circle\_pen      |
| 4    | 在句子下面画线             | I lost all my money                                                                                                                                                                                                                   | I lost all my money                                                                                                                                                                                                                        | underline\_pen   |
|      | 讲解                  | 我丢了我所有的钱                                                                                                                                                                                                                              |                                                                                                                                                                                                                                            |                  |
|      | 讲解                  | ，and，并且你把我                                                                                                                                                                                                                            |                                                                                                                                                                                                                                            |                  |
| 5    | 圈画单词                | drop                                                                                                                                                                                                                                  | drop                                                                                                                                                                                                                                       | circle\_pen      |
|      | 讲解                  | 扔                                                                                                                                                                                                                                     |                                                                                                                                                                                                                                            |                  |
|      | 讲解                  | on a random street in any English-speaking country                                                                                                                                                                                    |                                                                                                                                                                                                                                            |                  |
|      | 讲解                  | 他还挺客气你看他至少要求还得是个                                                                                                                                                                                                                      |                                                                                                                                                                                                                                            |                  |
| 6    | 在句子下面画线             | English-speaking country                                                                                                                                                                                                              | English-speaking country                                                                                                                                                                                                                   | underline\_pen   |
|      | 讲解                  | 看来比起学语言Naval还是觉得赚钱更容易，                                                                                                                                                                                                                |                                                                                                                                                                                                                                            |                  |
|      | 讲解                  | 五到十年间，他就会                                                                                                                                                                                                                             |                                                                                                                                                                                                                                            |                  |
| 7    | 在句子下面鼠标划一划来做弱强调，不留痕 | be wealthy again                                                                                                                                                                                                                      | be wealthy again                                                                                                                                                                                                                           | underline\_mouse |
|      | 讲解                  | 那为什么呢？                                                                                                                                                                                                                                |                                                                                                                                                                                                                                            |                  |
|      | 讲解                  | because it’s just a                                                                                                                                                                                                                   |                                                                                                                                                                                                                                            |                  |
| 8    | 圈画单词                | skillset                                                                                                                                                                                                                              | skillset                                                                                                                                                                                                                                   | circle\_pen      |
|      | 讲解                  | 在传统的英语课里，老师会告诉你这是‘技能组合’。但在我们的语境里，我希望你把它理解为你的 Tech Stack。 这就好比你是一个全栈工程师，即便你电脑丢了、代码库没了，但你脑子里的逻辑架构、算法思维还在。只要给你一台新电脑，你就能重构整个系统。                                                                                                           |                                                                                                                                                                                                                                            |                  |
|      | 讲解                  | 后面这句：                                                                                                                                                                                                                                 |                                                                                                                                                                                                                                            |                  |
| 9    | 在句子下面画线             | that anyone can develop                                                                                                                                                                                                               | that anyone can develop                                                                                                                                                                                                                    | underline\_pen   |
|      | 讲解                  | 这不仅仅是‘人人皆可学会’的意思。作为PM，你要看到这背后的开源精神。Naval 在暗示：这就好像财富是一套开源代码，文档就在那儿                                                                                                                                                                     |                                                                                                                                                                                                                                            |                  |

