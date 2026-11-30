# 期刊卷期公众号导读 Skill

这是一个把期刊正式卷期整理成微信公众号论文导读的 Codex Skill。它适用于岩土、岩石、交通岩土等期刊，也可以处理其他有出版社卷期目录和公开摘要的学术期刊。

## 它会生成什么

- 带日期、Volume、Issue、分辑编号的公众号标题，例如 `Volume 21, Issue 10 (1)`
- 纯排版封面 PNG，不使用 AI 插画
- 每 10 篇一辑的论文目录和逐篇导读；下一辑依次标为（2）、（3）
- 可在浏览器打开的单文件 HTML
- “复制标题”和“复制完整正文”按钮
- 每篇论文的 DOI、出版社卷期页和资料来源说明

每篇导读包含：研究主题、研究方法、关键创新点、核心结论、实验／案例类型、学术启发，并保留英文题目、中文题目、作者、页码和线上发表日期。

## 使用方式

### 下载与安装

打开 [GitHub 仓库](https://github.com/linxi9695-netizen/journal-volume-wechat-guide)，点击 **Code → Download ZIP**，解压后保留整个目录。确认目录内直接有 `SKILL.md`，并且 `references/workflow.md` 仍在原位。下载后的文件夹名称可以改为 `journal-volume-wechat-guide`。

**Antigravity 全局安装（Windows PowerShell）：**

```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.gemini\config\skills" | Out-Null
git clone https://github.com/linxi9695-netizen/journal-volume-wechat-guide.git "$env:USERPROFILE\.gemini\config\skills\journal-volume-wechat-guide"
```

没有 Git 时，把下载并解压的文件夹放在 `%USERPROFILE%\.gemini\config\skills\journal-volume-wechat-guide`，使 `SKILL.md` 位于该文件夹根目录。只想在一个项目中使用，可放在该项目的 `.agents\skills\journal-volume-wechat-guide`。在 Antigravity 中打开新对话，输入 `/journal-volume-wechat-guide`，或直接用下面的自然语言请求；独立 IDE 也可在代理侧栏的 **Customizations** 查看已识别的 Skill。

**Codex 项目内安装（在项目根目录运行 PowerShell）：**

```powershell
New-Item -ItemType Directory -Force -Path .agents\skills | Out-Null
git clone https://github.com/linxi9695-netizen/journal-volume-wechat-guide.git .agents\skills\journal-volume-wechat-guide
```

之后在该项目中打开 Codex，输入 `使用 $journal-volume-wechat-guide ...`。Codex 会扫描项目根目录下的 `.agents/skills`；仅把仓库克隆到项目的任意普通文件夹，不会自动成为可用 Skill。若希望所有项目都能使用，可克隆到 `%USERPROFILE%\.agents\skills\journal-volume-wechat-guide`。已有克隆可在对应目录执行 `git pull` 更新。

### 调用示例

在 Antigravity 中输入：

```text
/journal-volume-wechat-guide 整理 Acta Geotechnica 最新正式期次，每次10篇，生成可复制到公众号的 HTML。
```

在 Codex 中输入：

```text
使用 $journal-volume-wechat-guide 整理 Acta Geotechnica 最新正式期次，每次10篇，生成可复制到公众号的 HTML。
```

也可以指定期刊和卷期：

```text
使用 $journal-volume-wechat-guide 整理 Rock Mechanics and Rock Engineering Volume 59, Issue 9，第2辑，选第11—20篇。
```

默认使用出版社的正式卷期目录和论文摘要，每辑 10 篇。标题和封面只写“论文导读”，分辑编号表示第几篇公众号文章；正文引言写本辑实际收录的论文序号。需要其他篇数、只列题目或加入指定图片时，在请求中说明。

## 公众号发布

打开生成的完整 HTML，点击“复制标题”和“复制完整正文”，分别粘贴到公众号编辑器；封面位使用页面中的“下载封面图”单独上传。HTML 中的封面已经内嵌，正文复制时不依赖原始图片路径。公众号可能清理粘贴后的图片或样式，请在编辑器内检查实际效果。

Skill 默认只生成和检查草稿材料。打开公众号草稿、粘贴或发布属于外部操作，需要用户明确要求，并且浏览器必须已经处于授权状态。

## 设计原则

本 Skill 会区分“期次月份”和“论文线上发表日期”，按出版社目录顺序选文，优先保留摘要中的数值和适用条件，并避免把 Online First 误写成最新正式期次。文章正文使用扁平单列排版，以减少公众号粘贴后背景、边框和缩进被清理造成的错位。

## GitHub 发布

这个目录可直接放入 GitHub 仓库。请保留 `SKILL.md`、`README.md`、`references/workflow.md` 和 `agents/openai.yaml` 的目录结构。Skill 指令与使用说明均为简体中文。
