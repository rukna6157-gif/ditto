**全称**: Structured Teaching Event Protocol结构化教学事件协议

**版本**: 2.0

**最后更新**: 2026-01-08

**维护人**: Ryan

***

## 1. 协议概述

STEP 2.0 是一种用于描述多媒体教学剧本、交互逻辑与时间轴调度的标准 JSON 数据协议。

### 核心设计理念

1. **内容与样式解耦 (Content-Style Decoupling)**: 本协议**不包含**任何坐标 (x,y)、颜色、字号等渲染样式信息。它只描述“有什么内容”以及“在什么时间发生什么逻辑”。所有的视觉表现由渲染引擎根据皮肤 (Theme) 决定。

2. **资源集中管理**: 所有媒体资源在 `source` 字段统一声明，便于预加载和缓存。

3. **细粒度交互 (Token-Level Interaction)**: 通过 `tokens` 结构支持对文本中单个单词或字符的精确操作（如逐词高亮、点击查词）。

4. **LLM 友好 (LLM-Friendly)**: 结构设计逻辑严密，减少了冗余字段，便于大型语言模型 (LLM) 生成和校验。

***

## 2. 数据结构概览

根对象包含以下四个核心模块：

***

## 3. 详细字段定义

### 3.1 Meta (元数据)

```json
"meta": {
    "title": "英语口译精读课 - 第一讲",
    "step_version": "2.0",
    "created_at": "2026-01-08",
    "updated_at": "2026-01-08",
    "author": "Ryan",
    "description": "本课程主要讲解..."
}
```

### 3.2 Source (资源池)

定义剧本中用到的所有媒体资产。

```json
"source": [
    {
        "id": "uuid_string",       // 资源唯一ID
        "type": "audio",           // 枚举: audio, video, image
        "url_type": "local",       // 枚举: local (本地路径), url (网络地址)
        "url": "assets/1.mp3",     // 路径
        "info": {                  // 选填：辅助技术参数
        "duration": 15000,
            "width": 1920,
            "height": 1080
        }
    }
]
```

### 3.3 Slides (内容层)

定义幻灯片或页面的逻辑结构。注意：此处不定义元素位置，仅定义流式逻辑顺序。

* **dom\_box**: 页面内的逻辑容器列表。

* **tokens**: **(核心)** 用于精细控制的文本单元。将文本拆分为 token 对象数组，以便 TimeLine 引用。

```json
"slides": [
    {
        "id": "s1",                // 幻灯片ID
        "dom_box": [
            {
                "id": "s1b1",      // 元素ID
                "type": "text",    // 枚举: text, image, video
                "content": "I like apple", // 完整可读文本（用于备份或简易渲染）
                "source_id": "",   // 若 type 为 image/video，此处填 source 中的 id
                "tokens": [  // 核心：文本被拆解为带 ID 的 Token，供时间轴引用
                    { "t": "I", "id": "s1b1w1" },
                    { "t": "like", "id": "s1b1w2" },
                    { "t": "apple", "id": "s1b1w3" }
                ]
            }
        ]
    }
]
```

### 3.4 Timeline (逻辑层)

定义在特定时间点发生的动作。

```json
"timeline": [
    {
        "slide_id": "s1",          // 关联的 Slide ID
        "actions": [
            {
                "start": 1000,     // 开始时间 (ms)
                "end": 2000,       // 结束时间 (ms)
                "action_type": "highlight_batch", // 动作类型 (见附录)
                "sync_mode": "karaoke", // 同步模式 (见下方说明)
                "target_box_id": "s1b1", // 作用的目标容器 ID
                "target_token_ids": ["s1b1w1", "s1b1w2"], // 作用的具体 Token ID 列表
                "utterances": [ // 仅在 sync_mode = karaoke 时必填，数组长度必须与 target_token_ids 长度一致
                    { "start": 1000, "end": 1500 },
                    { "start": 1501, "end": 2000 }
                ],
                
                // 动作的附加参数 (根据 action_type 变化)
                "action_info": {
                    "arrow_from": "s1b1w1",
                    "arrow_to": "s1b1w2",
                    "popup_type": "knowledge_card",
                    "popup_content_id": "db_id_123"
                }
            }
        ]
    }
]
```

#### Sync Mode (同步模式) 说明

* **`karaoke`**: **卡拉OK模式**。必须提供 `utterances` 数组。渲染引擎会根据 utterances 的时间戳，精确地在每个 Token 上触发动画（如逐字变色）。

* **`linear`**: **线性模式**。不需要 `utterances`。渲染引擎会计算从 `start` 到 `end` 的时长，线性地过渡动画（如从 Token A 平滑画线到 Token B）。

* **`instant`**: **瞬时模式**。动作在 `start` 时间点立即完成，无过渡动画。

***

## 4. 枚举值字典 (Enums)

### Action Type (动作类型)

***

## 5. 完整 JSON 示例

```json
{
    "meta": {
        "title": "示例课程",
        "step_version": "2.0",
        "created_at": "2026-01-08",
        "author": "Ryan"
    },
    "source": [
        {
            "id": "audio_01",
            "type": "audio",
            "url_type": "local",
            "url": "media/lesson1.mp3",
            "info": { "duration": 5000 }
        }
    ],
    "slides": [
        {
            "id": "s1",
            "dom_box": [
                {
                    "id": "text_box_1",
                    "type": "text",
                    "content": "Hello World",
                    "tokens": [
                        { "t": "Hello", "id": "w1" },
                        { "t": "World", "id": "w2" }
                    ]
                }
            ]
        }
    ],
    "timeline": [
        {
            "slide_id": "s1",
            "actions": [
                {
                    "start": 0,
                    "end": 2000,
                    "action_type": "highlight_each",
                    "sync_mode": "karaoke",
                    "target_box_id": "text_box_1",
                    "target_token_ids": ["w1", "w2"],
                    "utterances": [
                        { "start": 0, "end": 1000 },
                        { "start": 1000, "end": 2000 }
                    ],
                    "_comment": "0-2秒内，跟随音频逐词高亮 Hello 和 World"
                },
                {
                    "start": 2500,
                    "end": 3000,
                    "action_type": "arrow",
                    "sync_mode": "linear",
                    "target_box_id": "text_box_1",
                    "target_token_ids": ["w1", "w2"],
                    "action_info": {
                        "arrow_from": "w1",
                        "arrow_to": "w2"
                    },
                    "_comment": "2.5秒时，画一个从 Hello 指向 World 的箭头"
                }
            ]
        }
    ]
}
```

