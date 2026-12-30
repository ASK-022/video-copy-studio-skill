# 接手文案工坊与内容中台

**新任务从 [`main`](https://github.com/ASK-022/video-copy-studio-skill/tree/main) 开始。** 修复已有行为用 `fix/`，增加用户可用的能力用 `feat/`。一个分支只做一件事，向 `main` 提交拉取请求（PR）。

本仓库包含文案工坊、Agent Skill 和桌面更新器的参考源码。完整 AskFilm 剪辑台工程未包含在这里。需要安装包请看 [Releases](https://github.com/ASK-022/video-copy-studio-skill/releases)。

## 先选任务

| 要做的事 | 分支命名示例 | 提交时附上 |
| --- | --- | --- |
| 修复缺陷 | `fix/script-import-retry` | 复现步骤、预期与实际结果、修复前失败的用例 |
| 新增功能 | `feat/report-frame-filter` | 使用场景、入口、示例和兼容性检查 |
| 修改文档 | `docs/maintainer-guide` | 对应页面、链接和实测命令 |
| 维护测试或工具 | `chore/test-fixtures` | 受影响的检查和运行结果 |

以上为命名示例。当前工作见[分支列表](https://github.com/ASK-022/video-copy-studio-skill/branches)。按需建分支，合并后核对改动和其他 PR，再清理对应分支。报告缺陷可选 [bug](https://github.com/ASK-022/video-copy-studio-skill/labels/bug)，提出新功能可选 [enhancement](https://github.com/ASK-022/video-copy-studio-skill/labels/enhancement)。

## 第一次改代码

以下命令只取常用源码和测试目录，跳过大体积的历史安装包。准备 Git 和 Node.js，示例在 Windows、Node.js 24 下验证。

```sh
git clone --filter=blob:none --sparse --single-branch --branch main --no-tags https://github.com/ASK-022/video-copy-studio-skill.git newcomer
cd newcomer
git sparse-checkout set assets/studio/client scripts tests desktop-updater references agents
git switch -c fix/script-import-retry
node tests/test_script_documents.cjs
```

例如，脚本批量导入时有一份失败，重试应只处理失败文件。先读[已有用例](./tests/test_script_documents.cjs)，再看[导入队列](./assets/studio/client/web/script-documents.js)。改完重跑同一条命令，确认成功的文件没有被重复导入。如需提交，推到自己的 Fork，从该分支向本仓库的 `main` 发起 PR。

| 从哪个模块入手 | 看哪里 | 用什么验证 |
| --- | --- | --- |
| 商品信息与手工编辑 | [商品草稿](./assets/studio/client/web/product-drafts.js) | `node tests/test_product_drafts.cjs` |
| 报告截图和时间段匹配 | [画面选择](./assets/studio/client/web/report-media-core.js) | `node tests/test_report_media.cjs` |
| 稿件筛选和分段 | [工作流规则](./assets/studio/client/web/workflow-core.js) | `node tests/test_workflow.cjs` |
| 安装、更新与回滚 | [安装脚本](./scripts/install_skill.py) · [桌面更新器说明](./desktop-updater/README.md) | [安装用例](./tests/test_skill.py) · [桌面更新用例](./desktop-updater/test_contenthub_update.py) |

## 精选改动

| 分类 | 读这次改动 | 重点 |
| --- | --- | --- |
| 修复 | [升级时查找备份](https://github.com/ASK-022/video-copy-studio-skill/commit/4c0e1e26cf02788aba87ce993a635b3fd39a3e93) | 对照安装逻辑和回归测试 |
| 修复 | [浏览器依赖缺失](https://github.com/ASK-022/video-copy-studio-skill/commit/cebc9a56de1f95ba780072cf5f15e5693025dc91) | 在安装后检查 Chromium 能否使用 |
| 功能 | [文档导入与成稿管理](https://github.com/ASK-022/video-copy-studio-skill/commit/b30b8cfdb3783adc6c817762e52e63ab021c0efa) | 从网页输入跟到后端处理 |
| 功能 | [报告截图与工作流](https://github.com/ASK-022/video-copy-studio-skill/commit/5ae5369668c36bc31be113543af60623684df9bd) | 查看截图选择规则和对应测试 |

**单独保留的功能**　[`feat/offline-installer-r1`](https://github.com/ASK-022/video-copy-studio-skill/tree/feat/offline-installer-r1/desktop-updater) 保留了[尚未合入的离线安装源码](https://github.com/ASK-022/video-copy-studio-skill/commit/0dbcaf678ba4a56998d9113739f9aa604ad9aada)。它基于较早的桌面版本。继续开发时，从最新 `main` 建分支，逐项核对需要移植的源码与测试，保留当前更新清单。要复测该历史快照，可在单独目录执行以下命令，使用带 Tk 的 Python 3.12。

```sh
git clone --filter=blob:none --sparse --single-branch --branch feat/offline-installer-r1 --no-tags https://github.com/ASK-022/video-copy-studio-skill.git offline-r1
cd offline-r1
git sparse-checkout set desktop-updater
cd desktop-updater
python -B -m unittest -v test_contenthub_resources test_contenthub_offline_cloud
```

## 提交和发版

- PR 标题说明类型、模块和结果，例如 `fix(import) 重试时跳过已导入的脚本`。写清测试命令、结果和未覆盖的情况。避免附带个人资料、密钥、模型、真实稿件或安装分卷。
- 独立文案客户端使用 `v*` 标签和 `releases/latest.json`。内容中台桌面版使用 `contenthub-v*` 标签和 `releases/contenthub/latest.json`。两份清单分别签名，日常贡献保留原样。
- 查旧版本用[版本标签](https://github.com/ASK-022/video-copy-studio-skill/tags)。旧版打包、传输、恢复和校验记录可从[发布作业归档](https://github.com/ASK-022/video-copy-studio-skill/tree/archive/release-jobs-20261230)按原名和提交号找回。后续临时发布分支完成后，先核对版本、附件、更新源和可恢复的提交，再移出活动列表。
