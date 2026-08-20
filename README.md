# Journey Travel Guide Skill

一个可复用的 Codex 技能：把旅行需求整理成地图式、图文并茂、可离线打开的 HTML 旅行攻略。

技能以“皖南 7 天 6 晚”成品为视觉副本，保留米白纸张、森林绿、编辑式日程卡、原创静态路线图与纪实旅行配图语言；使用时会替换目的地、天数、路线、预算、交通和图片。

![皖南攻略模板预览](assets/preview.png)

## 能做什么

- 按真实地理关系规划少折返的多日路线；
- 生成带地标图标的原创静态路线图；
- 为封面和每天生成互不重复的场景配图；
- 整理当地美食、住宿区域与价格上限；
- 输出响应式 `index.html`、全部图片、地图源文件和整页预览；
- 对桌面端与手机端进行图片、溢出和脚本错误检查。

## 安装

```bash
git clone https://github.com/zhangyan-cn/journey-travel-guide-skill.git ~/.codex/skills/journey-travel-guide
```

重新启动 Codex 后即可使用。

## 使用示例

```text
使用 $journey-travel-guide，为我制作一套成都出发、川西小环线 6 天 5 晚的图文 HTML 攻略。
必须去四姑娘山、丹巴和新都桥，不去稻城；住宿每晚不超过 350 元，自驾，节奏适中。
```

建议同时提供出发日期、指定交通、必去与排除地点、住宿上限、同行人和希望参考的文章链接。涉及班次、票价、开放时间等易变信息时，技能会优先核验当前资料。

## 目录

```text
journey-travel-guide/
├── SKILL.md
├── agents/openai.yaml
├── references/workflow.md
└── assets/
    ├── preview.png
    └── template-site/
```

`references/workflow.md` 包含完整母提示词、单张配图提示词、地图绘制流程、路线变量表和交付检查清单。

## License

MIT

