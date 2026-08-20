# 纪实地图式旅行攻略：复用模板与工作流

技能目录中的 `assets/template-site/index.html` 是视觉与交互副本。复用时先复制整个 `assets/template-site/` 到新的路线目录，再保留版式、配色、卡片层级、地图表达和纪实配图语言，用新路线资料替换皖南内容；不应机械保留原地点或天数，也不要直接改写模板资产。

## 一、开始前填写

优先复制并填写 `assets/template-site/travel-route.example.json`，至少明确：

- 出发地、首站、返程地、出发日期与总天数；
- 指定车次或航班，以及已确认的抵达时刻；
- 必去、可选、排除和已去过的地点；
- 每晚住宿上限、房型与位置偏好；
- 体力、饮食、同行人、交通方式和特殊限制；
- 希望参考的文章、地图或图片链接。

若日期未知，车次、票价、营业时间、班船和门票不得写成确定事实；应标为“出发前复核”。

## 二、整套攻略母提示词

将方括号内容替换后使用：

```text
你是一名熟悉中国自由行、公共交通和旅行编辑设计的资深旅行策划师。请以所附旅行攻略网站为视觉和结构副本，为我制作一套可离线打开、图文并茂、地图式的 HTML 旅行攻略。

【基础信息】
出发地：[城市]
旅行日期：[日期或月份]
旅行天数：[N天N晚]
首站与指定交通：[车次/航班/抵达方式]
必去地点：[列表]
排除地点：[列表]
住宿要求：[每晚预算、房型、位置]
饮食兴趣：[列表]
体力与同行人：[说明]

【规划原则】
1. 先核验地理关系，再按少折返、交通可执行、体力递进的原则排线；不为了塞满景点而绕行。
2. 每天只设置一个核心体验，列明交通、游览节奏、住宿区域、预算和一个关键提醒。
3. 对车次、船班、票价、营业时间、天气开放条件等易变信息使用可靠来源核验，并注明查询日期或提醒复核。
4. 住宿给出“区域＋合理价格带＋选择标准”，不要虚构实时房价或保证某家酒店一定低于预算。
5. 美食按城市分组，写清适合几人、点菜避坑和当地吃法。

【页面结构】
保留参考副本的编辑感：全屏旅途主视觉、吸顶导航、路线速览、静态地图、逐日图文卡、美食专题、住宿预算卡、出发前工具箱和信息来源。视觉使用米白纸张、森林绿、低饱和金色、宋体标题与圆角卡片；桌面和手机均适配。

【地图】
依据真实经纬度与 Google Maps 的空间关系重新绘制原创静态地图，不复制地图瓦片。标出每天的核心节点、交通线型、方向箭头和标志性风景/建筑图标；附“非实时导航”说明，并保留可打开在线地图的按钮。

【配图】
为封面及每天生成不同的场景化横图。图片必须与当天地点和行动吻合，同一图片不得重复用于不同天。采用自然纪实旅行摄影：真实地标、自然光、雨后或晨雾质感、克制水墨氛围、低饱和色彩；无文字、Logo、水印、广告和不必要人群。

【交付与验收】
输出一个可双击打开的 index.html、assets 目录、高清静态地图、全部场景配图和完整页面预览。逐项检查链接、图片加载、重复图片、中文排版、移动端横向溢出和脚本错误。
```

## 三、单张旅行配图提示词模板

每一天单独调用一次，地点不同就必须使用不同提示词和独立文件名。

```text
Use case: photorealistic-natural
Asset type: [D1/D2…] landscape editorial photograph for a premium Chinese travel-guide website
Primary request: a realistic scene of [地点] featuring [核心地标/自然景观] and expressing [当天动作：抵达、徒步、坐船、逛古城等]
Scene/backdrop: [地貌、街巷、季节、天气]
Subject: [唯一视觉锚点，需与其他天明显不同]
Style/medium: refined natural documentary travel photography, realistic proportions and textures
Composition/framing: wide 3:2 horizontal composition, strong depth, suitable for cropping into a half-width website card
Lighting/mood: [清晨/傍晚/雨后] natural light, calm, restrained cinematic atmosphere
Color palette: warm neutral architecture, charcoal details, muted forest green and natural local colors
Constraints: geographically plausible; no readable signs; no modern advertisements; no logos; no watermark; no text; no unnecessary crowds
Avoid: fantasy architecture, oversaturation, postcard HDR, repeated composition or scenery used by [其他天]
```

典型视觉锚点示例：

- 城市首日：车站或城市地标＋清晨街道；
- 山岳：峰林、松树、索道或登山步道；
- 古城：石牌坊、城门、马头墙或老街；
- 江河湖泊：船、码头、倒影或两岸村落；
- 美食：当地代表菜的完整餐桌，不使用泛化宴席。

## 四、静态地图工作流

1. 收集每个节点的 WGS84 经纬度，记录名称、日期、交通方式和图标类型。
2. 按经纬度等比例投影到 SVG 画布，保持真实的南北与东西关系。
3. 分别使用实线、虚线和蓝色水路线表达公路、铁路、游船。
4. 为节点绘制当地标志图形，例如亭、桥、山峰、城门、牌坊、船或老街屋脊。
5. 标出明显绕行、当天往返和交通换乘，不用艺术曲线掩盖折返。
6. 导出 1600×1000 左右的 PNG，并保留可编辑的地图源文件。
7. 注明“点位关系依据真实坐标重新绘制；旅行线路示意，非实时导航”。

## 五、内容与设计工作流

1. **资料核验**：确认日期、地点、交通枢纽、官方开放条件和季节限制。
2. **地理排线**：先画节点关系，再决定住几晚；优先少搬行李、少折返。
3. **每日脚本**：每一天写标题、核心体验、交通、住宿、预算、提醒。
4. **配图规划**：先做“日期—地点—视觉锚点”表，避免重复生成或重复引用。
5. **地图绘制**：先坐标后美化，地图要能解释路线，而不只是装饰。
6. **页面组装**：复制现有 HTML 结构，替换标题、节点、日卡、美食、住宿和来源。
7. **事实复核**：易变信息加查询日期；无法确认的内容写成复核项。
8. **质量验收**：桌面 1280px 与手机 390px 各渲染一次，更新 `preview.png`。

## 六、交付前检查清单

- [ ] 必去和排除地点均已正确处理；
- [ ] 路线无无意义折返，换乘时间合理；
- [ ] 住宿价格带未超过用户上限；
- [ ] 每天只有一个核心体验且强度递进；
- [ ] 静态地图节点与正文一致；
- [ ] 每张日卡使用不同图片资源，图片内容与当天一致；
- [ ] 图片全部加载成功，alt 文本准确；
- [ ] 在线地图和购票链接可用；
- [ ] 页面在桌面与手机上无横向溢出；
- [ ] 页面无 JavaScript 错误；
- [ ] 预览图已更新。

## 七、推荐目录

```text
旅行路线名称/
├── index.html
├── travel-route.json
├── map-source.html
├── preview.png
└── assets/
    ├── hero-[route].png
    ├── d1-[place].png
    ├── d2-[place].png
    ├── ...
    └── route-map.png
```
