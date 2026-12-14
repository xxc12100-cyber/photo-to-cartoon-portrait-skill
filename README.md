# photo-to-cartoon-portrait-skill

GitHub Skills 集合，收录六类 AI 图片生成技能。每个技能以独立目录存放，目录内 `SKILL.md` 为技能启动文件，`agents/` 为面板显示配置，`references/` 存放提示词库。

## 技能列表

### 1. photo-to-cartoon-portrait-skill（卡通人像）
- 目录：根目录 `SKILL.md`
- 功能：将用户上传的人物照片转换为手绘卡通风格，保留五官辨识度，输出原图与卡通效果对比图，可配合 ins 风拼贴和动态展示。

### 2. photo-doodle-poster（拙趣涂鸦海报）
- 目录：`photo-doodle-poster/`
- 功能：基于单张实拍照片（美食、饮品、商品、人物、静物等），生成“真实摄影主体 + 稚拙简笔涂鸦 + 儿童手写标题”的拙趣手绘风竖版海报，默认 3:4（1080×1440）。

### 3. photo-to-printmaking-illustration（实景水彩风格化）
- 目录：`photo-to-printmaking-illustration/`
- 功能：把实拍照片做上下双宫格对比——上图完整保留实景原图，下图提取中心主体转成水彩/手绘插画，居中留白不铺满，下方配与画面意境对应的英文短句；可追加仅让插画部分动起来的 5 秒动态短片。通用提示词见 `references/prompts.md`。

### 4. apple-christmas-collage（苹果圣诞拼贴）
- 目录：`apple-christmas-collage/`
- 功能：把 4 张照片嵌入完整红苹果三段式拼贴海报——上段放标题、中段 2×2 四宫格照片、下段放英文短句，四周配圣诞手绘装饰，默认 3:4（1080×1440）。通用提示词见 `references/prompt.md`。

### 5. door-god-nianhua（年画门神）
- 目录：`door-god-nianhua/`
- 功能：把宠物 / 人物照片转成中国传统年画门神形象，金色鱼鳞铠甲、盔头翎羽、毛绒袖口、飘带腰牌，红底洒金，顶部吉祥大字与竖排吉祥语；支持单人居中或成对分立。通用提示词见 `references/prompt.md`。

### 6. nianhua-wawa-doll（年画娃娃）
- 目录：`nianhua-wawa-doll/`
- 功能：把人物照片转成单人传统年画胖娃娃，红金锦缎、朱砂笑眼，内置六类吉祥主题：骑羊献瑞、锦鲤送财、莲花童子、迎春贺喜、骑鱼纳福、牡丹富贵，可叠加羊年生肖氛围。通用提示词见 `references/prompt.md`。

## 目录结构

```text
.
├── README.md
├── LICENSE
├── SKILL.md                          # 卡通人像技能
├── photo-doodle-poster/
│   ├── SKILL.md                      # 拙趣涂鸦海报技能
│   └── agents/
│       ├── doubao.yaml
│       └── openai.yaml
├── photo-to-printmaking-illustration/
│   ├── SKILL.md                      # 实景水彩风格化技能
│   ├── references/
│   │   └── prompts.md                # 双宫格对比图 / 动态视频提示词库
│   └── agents/
│       ├── doubao.yaml
│       └── openai.yaml
├── apple-christmas-collage/
│   ├── SKILL.md                      # 苹果圣诞拼贴技能
│   ├── references/
│   │   └── prompt.md                  # 四宫格拼贴提示词库
│   └── agents/
│       ├── doubao.yaml
│       └── openai.yaml
├── door-god-nianhua/
│   ├── SKILL.md                      # 年画门神技能
│   ├── references/
│   │   └── prompt.md                  # 单人 / 成对门神提示词库
│   └── agents/
│       ├── doubao.yaml
│       └── openai.yaml
└── nianhua-wawa-doll/
    ├── SKILL.md                      # 年画娃娃技能
    ├── references/
    │   └── prompt.md                 # 六类单人娃娃主题提示词库
    └── agents/
        ├── doubao.yaml
        └── openai.yaml
```

## 使用方式

1. 在支持 Skills 导入的 AI 平台选择本仓库地址。
2. 平台读取对应技能目录下的 `SKILL.md` 作为启动文件，提示词库见各技能 `references/`。
3. 按技能要求上传照片，按规则生成对应风格作品。

## 开源协议

本项目采用 MIT License，可自由使用、修改和分发。
