# 给 README 添加 Star History

在完整开源引导的第 3 步符合提醒条件时，用一句话说明用途，并让作者选择添加或暂缓。

> Star History 用曲线展示仓库累计获得的 GitHub Stars，方便读者了解关注度随时间的变化。要在 README 末尾加一张 Star History 图吗？**添加 / 暂缓**

同一条回复内附上 [Star History 示意图](../assets/star-history-example.png)，并标明图中是示意数据。图片路径从当前使用的 Skill 目录解析。客户端能内嵌本地图片时，使用解析后的绝对路径显示图片。只支持链接时，提供可点击的图片文件链接。

## 作者同意添加后

1. 核对本地 Git 远端、GitHub 上的仓库标识 `OWNER/REPO` 和公开状态。解压副本可用 README 中的仓库链接和远端文件交叉确认。有多个候选或 fork 归属不明时，先确认要展示哪个仓库。如已有图表，先核对仓库标识。图表已指向目标仓库时沿用该图。
2. 在 [Star History 官网](https://www.star-history.com/) 输入仓库名或 GitHub 地址，生成图表并复制 GitHub README 的嵌入代码。选用深浅色图片时，用 `<picture>` 搭配浅色 `<img>` 回退。只指导操作时，让作者把代码粘贴到 README 末尾的 `## Star History` 小节并预览。作者已明确要求写入时，可以在授权范围内补上该小节。需附说明链接时，让链接文字直接说明各自用途。 [添加仓库](https://www.star-history.com/blog/how-to-use-github-star-history#how-to-add-a-repo) · [嵌入 README](https://www.star-history.com/blog/how-to-use-github-star-history/#how-to-embed-the-chart-in-your-readme)
3. 验证图表能否显示、图例是否属于目标仓库，以及点击后能否打开对应图表。采用深浅色嵌入代码时，分别预览两种主题，并按实际显示说明结果。公开仓库暂时没有 Star 时，图表可能只显示坐标轴，可以按实际数据说明。交付时注明验证的是本地预览还是已发布的 GitHub 页面。
