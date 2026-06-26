# Claude Code Skills Collection

> 41 个 Claude Code 技能，已脱敏处理。

## 📁 技能分类

### 原生技能 (1 个)

| 技能 | 说明 | GitHub |
|------|------|--------|
| `humanizer` | 去 AI 痕迹文本润色，检测 33 种 AI 写作模式 | [blader/humanizer](https://github.com/blader/humanizer) |

### cc-switch 技能包 (15 个)

| 技能 | 说明 | GitHub |
|------|------|--------|
| `clean-code-mentor` | 生产级代码教学导师 | - |
| `docx` | Word 文档读写编辑 | - |
| `excalidraw-diagram-generator` | Excalidraw 图表生成 | - |
| `frontend-design` | 高质量前端界面设计 | - |
| `git-commit` | 智能 Git 提交 | - |
| `ima-skill` | 腾讯 IMA 知识库操作 | - |
| `modern-dev` | 现代化技术栈强制 | - |
| `modern-ui-builder` | 现代 UI 组件构建 | - |
| `pdf` | PDF 全功能操作 | - |
| `pptx` | PowerPoint 读写编辑 | - |
| `prd` | 产品需求文档生成 | - |
| `refactor` | 手术级代码重构 | - |
| `skill-creator` | 技能创建与优化 | - |
| `web-access` | 网络访问/爬虫/CDP 浏览器 | [eze-is/web-access](https://github.com/eze-is/web-access) |
| `xlsx` | Excel 电子表格操作 | - |

### 飞书/Lark 技能包 (24 个)

> 需要 `lark-cli` 二进制依赖

| 技能 | 说明 |
|------|------|
| `lark-shared` | 共享基础：认证、权限、身份切换 |
| `lark-approval` | 审批流程管理 |
| `lark-attendance` | 考勤打卡查询 |
| `lark-base` | 多维表格操作 |
| `lark-calendar` | 日历与会议管理 |
| `lark-contact` | 通讯录查询 |
| `lark-doc` | 云文档创建编辑 |
| `lark-drive` | 云盘文件管理 |
| `lark-event` | 实时事件监听 |
| `lark-im` | 即时通讯 |
| `lark-mail` | 邮件管理 |
| `lark-markdown` | Markdown 文件操作 |
| `lark-minutes` | 会议纪要/录音 |
| `lark-okr` | OKR 目标管理 |
| `lark-openapi-explorer` | OpenAPI 探索 |
| `lark-sheets` | 电子表格操作 |
| `lark-skill-maker` | 自定义技能创建 |
| `lark-slides` | 幻灯片创建编辑 |
| `lark-task` | 任务管理 |
| `lark-vc` | 视频会议查询 |
| `lark-whiteboard` | 白板操作 |
| `lark-wiki` | 知识库管理 |
| `lark-workflow-meeting-summary` | 会议纪要汇总 |
| `lark-workflow-standup-report` | 站立报告生成 |

## 📦 安装方式

### 方式一：符号链接（推荐）

```bash
# 创建技能目录
mkdir -p ~/.claude/skills

# 链接各个技能
for skill in /path/to/skills-export/*/; do
  name=$(basename "$skill")
  ln -sf "$skill" ~/.claude/skills/
done
```

### 方式二：复制

```bash
cp -r /path/to/skills-export/* ~/.claude/skills/
```

### 方式三：按需安装

```bash
# 只安装需要的技能
ln -sf /path/to/skills-export/humanizer ~/.claude/skills/
ln -sf /path/to/skills-export/web-access ~/.claude/skills/
```

## 🔗 外部依赖

| 技能 | 依赖 | 安装方式 |
|------|------|----------|
| `humanizer` | 无 | 直接使用 |
| `web-access` | Node.js, Chrome | `npm install` |
| `lark-*` | `lark-cli` | 参考 lark-cli 文档 |
| `docx/pdf/pptx/xlsx` | Python | `pip install python-docx` 等 |

## ⚠️ 注意事项

1. **飞书技能**需要先安装 `lark-cli` 并完成认证
2. **web-access** 需要 Chrome 浏览器和 Node.js 环境
3. **文档处理技能** (docx/pdf/pptx/xlsx) 需要 Python 环境
4. 所有技能均为符号链接，修改源文件会同步更新

## 📄 许可证

- `humanizer`: MIT License
- `web-access`: MIT License
- 其他技能：参见各技能目录下的 LICENSE 文件
