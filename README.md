# 内容中台历史发布作业

[回到主线](https://github.com/ASK-022/video-copy-studio-skill/tree/main) · [下载已发布版本](https://github.com/ASK-022/video-copy-studio-skill/releases) · [查询原分支和完整提交号](./branches.tsv)

本页记录 2026 年 12 月 30 日整理的历史分支。标签 `archive/release-jobs-20261230` 保存了 23 条旧发布作业分支的末次提交及其历史。归档提交只含索引，每个作业的原提交都是它的直接父提交。无需将这些作业合入主线。

| 作业 | 数量 | 内容 |
| --- | ---: | --- |
| 构件装配 | 6 | 准备安装包和发布附件 |
| 传输 | 10 | 分卷和已签名文件的临时传送 |
| 恢复 | 6 | 中断后的补传、缓存和整包恢复 |
| 公开校验 | 1 | 从公开入口核对已发布文件 |

另外，4 条版本快照已有同一提交的 `contenthub-v1.2.0` 至 `contenthub-v1.2.3` 标签。[离线安装功能](https://github.com/ASK-022/video-copy-studio-skill/commit/0dbcaf678ba4a56998d9113739f9aa604ad9aada) 独立保留在 `feat/offline-installer-r1`。原名与保留位置均见上表链接。

## 查找一次旧作业

在本仓库的本地副本中执行以下命令。示例只读取提交说明，不下载历史安装分卷。

```sh
git fetch --filter=blob:none --no-tags origin refs/tags/archive/release-jobs-20261230:refs/tags/archive/release-jobs-20261230
git show archive/release-jobs-20261230:branches.tsv
git log -1 --oneline dddfc35e48d6d4c1c233641ae5d05809998f7ed6
```

需要进一步检查时，用清单中对应的完整提交号在本地创建临时分支。旧作业可能包含一次性上传流程，查看历史无需再次运行工作流。

## 按版本查找

| 版本 | 用途 | 原提交 |
| --- | --- | --- |
| 1.2.3 | 恢复 | [`dddfc35e48`](https://github.com/ASK-022/video-copy-studio-skill/commit/dddfc35e48d6d4c1c233641ae5d05809998f7ed6) |
| 1.2.3 | 恢复 | [`1a26cb7fa5`](https://github.com/ASK-022/video-copy-studio-skill/commit/1a26cb7fa5cd15c6e9eed45f3903440846f1c7fd) |
| 1.3.0 | 构件装配 | [`73d1c7b9ae`](https://github.com/ASK-022/video-copy-studio-skill/commit/73d1c7b9aed4be068c556211b04862d9c71e4438) |
| 1.3.1 | 构件装配 | [`533c476d51`](https://github.com/ASK-022/video-copy-studio-skill/commit/533c476d516314a356edb918558861c16cb78bcd) |
| 1.3.2 | 构件装配 | [`453a8a77c3`](https://github.com/ASK-022/video-copy-studio-skill/commit/453a8a77c3876f7e296b8397059b32b731758414) |
| 1.3.2 | 传输 | [`0c8b1acdae`](https://github.com/ASK-022/video-copy-studio-skill/commit/0c8b1acdaeee4a303f517f2400e1265e9e85de56) |
| 1.3.3 | 构件装配 | [`03733f4ee3`](https://github.com/ASK-022/video-copy-studio-skill/commit/03733f4ee3d1b4948c8c42d039f045642b227dc3) |
| 1.3.3 | 传输 | [`92ff701c8a`](https://github.com/ASK-022/video-copy-studio-skill/commit/92ff701c8a0d9dc1eb72b2d74281af1f49830c12) |
| 1.3.4 | 构件装配 | [`eccc5571ed`](https://github.com/ASK-022/video-copy-studio-skill/commit/eccc5571edeb585357dec53b2c7ad501341cd839) |
| 1.3.4 | 公开校验 | [`7c954de7aa`](https://github.com/ASK-022/video-copy-studio-skill/commit/7c954de7aa2c30112efaa9e0b99e7883e111ef11) |
| 1.3.4 | 恢复 | [`5a5245aa62`](https://github.com/ASK-022/video-copy-studio-skill/commit/5a5245aa6294e7b14b2739ea3634521b8de96c03) |
| 1.3.4 | 恢复 | [`b8e421a055`](https://github.com/ASK-022/video-copy-studio-skill/commit/b8e421a0553ced1740574e5da08de433f6d241ad) |
| 1.3.4 | 恢复 | [`03124fd488`](https://github.com/ASK-022/video-copy-studio-skill/commit/03124fd488af6c9c9afcab739f5ca11d976a410e) |
| 1.3.4 | 传输 | [`e0844b45db`](https://github.com/ASK-022/video-copy-studio-skill/commit/e0844b45dba3d353d19008e21a3a8417dd7d34cf) |
| 1.4.0 | 传输 | [`6352d6006f`](https://github.com/ASK-022/video-copy-studio-skill/commit/6352d6006f3ddb397535152c33620b31c210d750) |
| 1.4.0 | 构件装配 | [`0ffa2e57d7`](https://github.com/ASK-022/video-copy-studio-skill/commit/0ffa2e57d72d314c9f3e6544c9dd239f5e6482fb) |
| 1.4.0 | 传输 | [`b1cb036eae`](https://github.com/ASK-022/video-copy-studio-skill/commit/b1cb036eaebb42827c5085976dd5b042ba259343) |
| 1.5.0 | 恢复 | [`a5b59133d2`](https://github.com/ASK-022/video-copy-studio-skill/commit/a5b59133d2e97e3af4456474dbddfbb0e9d04e0a) |
| 1.5.0 | 传输 | [`1fc9da67f9`](https://github.com/ASK-022/video-copy-studio-skill/commit/1fc9da67f9564c7c7a7d5055ff60a6efbbbf1b3e) |
| 1.5.0 | 传输 | [`386b7620d7`](https://github.com/ASK-022/video-copy-studio-skill/commit/386b7620d7803878bdfbd50e860e24f8a0dd9e98) |
| 1.6.0 | 传输 | [`33f4fb05b9`](https://github.com/ASK-022/video-copy-studio-skill/commit/33f4fb05b9a491be752d59a8833a6e71438cc8a6) |
| 1.7.0 | 传输 | [`f82c7cf1d9`](https://github.com/ASK-022/video-copy-studio-skill/commit/f82c7cf1d94d85b7d9fc8235e75e7078c125f9fe) |
| 1.8.0 | 传输 | [`09eb3f65f5`](https://github.com/ASK-022/video-copy-studio-skill/commit/09eb3f65f5e2cf8e8d7e3f4704612b50f98a5d0b) |
