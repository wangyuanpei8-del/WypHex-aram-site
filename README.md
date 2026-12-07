# 海斗助手

<!-- update-status:start -->
## 更新记录

- 项目最近更新：2026-12-07 20:53:50（UTC+9）
- 数据最近写入：2026-12-07 20:53:50（UTC+9）
- 来源数据截至：2026-12-01（AramHex 第 24 期，版本 16.23，35856464 局）

以上时间由自动流程维护。数据无变化时不刷新“数据最近写入”；项目更新时间表示提交记录，不代表已经部署成功。
<!-- update-status:end -->

查询英雄联盟“海克斯大乱斗”每个英雄的海克斯胜率排名、推荐组合和推荐出装。

网站：https://wangyuanpei8-del.github.io/WypHex-aram-site/

## 使用

- 搜索英雄中文名、称号、外号或英文名，或在“英雄分类”页点头像进入详情。
- 海克斯按该英雄搭配胜率排序，可按棱彩、黄金、白银筛选，每档最多 50 个。鼠标停在海克斯上（手机点名称）看效果说明。
- 推荐组合可点「看攻略」；推荐出装少于 1000 场标橙色，仅供参考。

## 数据来源

- 胜率和出装：[AramHex 开放数据](https://github.com/czgreat/aramhex-data)（CC BY-NC 4.0，国服海斗对局统计）。
- 推荐组合：[arammayhem.com 公开数据](https://arammayhem.com/data/)（Data: arammayhem.com，CC BY 4.0）。
- 海克斯效果说明：[Hexdata](https://hexdata.com.cn/)。
- 名称和图标来自游戏资源（CommunityDragon 等）。本站为非官方工具，与 Riot Games 无关联。

## 自动更新

`.github/workflows/update.yml` 每天北京时间 10:25 运行一次（也可在 Actions 里手动运行“自动更新”）：下载上面几份数据，生成 `data/data.js`，有变化才提交。GitHub Pages 发布 `main` 分支。

## 文件

| 文件 | 用途 |
| --- | --- |
| `index.html`、`assets/app.*` | 主页面 |
| `heroes.html`、`assets/heroes.*` | 英雄分类页 |
| `data/heroes.json` | 英雄中文名、别名（新英雄要在这里补上） |
| `data/data.js` | 生成的网页数据（不要手改） |
| `scripts/` | 下载数据、生成网页数据、补图标、更新本文件顶部时间 |
