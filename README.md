# photo-to-cartoon-portrait-skill

GitHub Skills 集合，每个技能以独立目录存放，目录内 `SKILL.md` 为技能启动文件，`agents/` 为面板显示配置。

## 技能列表

### 1. photo-to-cartoon-portrait-skill（卡通人像）
- 目录：根目录 `SKILL.md`
- 功能：将人物照片转换为手绘卡通风格，保留五官辨识度，输出原图与卡通效果对比图。

### 2. photo-doodle-poster（拙趣涂鸦海报）
- 目录：`photo-doodle-poster/`
- 功能：基于单张实拍照片生成“真实摄影主体 + 稚拙简笔涂鸦 + 儿童手写标题”的拙趣手绘风竖版海报，默认 3:4。

### 3. photo-to-printmaking-illustration（实景水彩风格化）
- 目录：`photo-to-printmaking-illustration/`
- 功能：实拍照片上下双宫格对比，上图实景，下图水彩插画居中留白，配英文短句；提示词库见 `references/prompts.md`。

### 4. apple-christmas-collage（苹果圣诞拼贴）
- 目录：`apple-christmas-collage/`
- 功能：4 张照片嵌入红苹果三段式拼贴海报，2×2 四宫格；提示词库见 `references/prompt.md`。

### 5. door-god-nianhua（年画门神）
- 目录：`door-god-nianhua/`
- 功能：宠物 / 人物转传统年画门神形象，金色铠甲、盔头翎羽、飘带腰牌，红底洒金；提示词库见 `references/prompt.md`。

### 6. nianhua-ride-sheep（骑羊献瑞）
- 目录：`nianhua-ride-sheep/`
- 功能：人物照片转单人骑羊年画娃娃，三阳开泰羊年主题，温顺小白羊、羊角红绳铃铛、祥云暖光。

### 7. nianhua-koi-wealth（锦鲤送财）
- 目录：`nianhua-koi-wealth/`
- 功能：人物照片转单人抱锦鲤年画娃娃，年年有余，大红锦鲤、金元宝铜钱、水波莲花。

### 8. nianhua-lotus-boy（莲花童子）
- 目录：`nianhua-lotus-boy/`
- 功能：人物照片转单人莲花童子年画娃娃，连生贵子，手捧盛开莲花、莲叶水波。

### 9. nianhua-spring-welcome（迎春贺喜）
- 目录：`nianhua-spring-welcome/`
- 功能：人物照片转单人迎春贺喜年画娃娃，迎春纳福，捧寿桃聚宝盆、红灯笼福袋。

### 10. nianhua-ride-fish（骑鱼纳福）
- 目录：`nianhua-ride-fish/`
- 功能：人物照片转单人骑鱼年画娃娃，吉庆有余，骑大红锦鲤、莲花祥云、水波。

### 11. nianhua-peony-rich（牡丹富贵）
- 目录：`nianhua-peony-rich/`
- 功能：人物照片转单人牡丹富贵年画娃娃，富贵有余，怀抱小锦鲤、盛开牡丹花丛。

## 目录结构

```text
.
├── README.md
├── LICENSE
├── SKILL.md                              # 1. 卡通人像
├── photo-doodle-poster/                   # 2. 拙趣涂鸦海报
├── photo-to-printmaking-illustration/     # 3. 实景水彩风格化
├── apple-christmas-collage/               # 4. 苹果圣诞拼贴
├── door-god-nianhua/                      # 5. 年画门神
├── nianhua-ride-sheep/                    # 6. 骑羊献瑞
├── nianhua-koi-wealth/                    # 7. 锦鲤送财
├── nianhua-lotus-boy/                     # 8. 莲花童子
├── nianhua-spring-welcome/                # 9. 迎春贺喜
├── nianhua-ride-fish/                     # 10. 骑鱼纳福
└── nianhua-peony-rich/                    # 11. 牡丹富贵
```

每个年画娃娃技能目录内：

```text
<skill>/
├── SKILL.md          # 技能启动文件 + 专属提示词
└── agents/
    ├── doubao.yaml
    └── openai.yaml
```

## 使用方式

1. 在支持 Skills 导入的 AI 平台选择对应技能目录或本仓库地址。
2. 平台读取目录下的 `SKILL.md` 作为启动文件。
3. 按技能要求上传人物照片，生成对应风格作品。

## 开源协议

本项目采用 MIT License，可自由使用、修改和分发。
