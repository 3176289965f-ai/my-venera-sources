# my-venera-sources

Xiang 的 Venera 合并漫画源列表。

- 共 49 条（60→50 是 2026-11-27 精简，50→49 是 2026-12-04 删除好看漫画）；最初去重后版本：官方 venera-configs（33 条）+ handahao666-boop/venera_comic_source（44 条），按 key 去重，重叠 15 个，删重复 2 个（拷贝漫画多账号版、爱看漫旧版）。
- 每条只留 `url`，指向原仓库的 jsdelivr 地址，Venera 按 url 拉取 `.js` 文件。
- 登录、非大陆 IP 的源不算坏，照常保留并附注条件。
- 本仓库由 Dom 每日检查原仓库变化：原仓库删源、改名、换文件、升版本时，同步更新这里的 `index.json` 并通知 Xiang；以后有新源也可以发给 Dom 分析去重后加进来。

使用方法（Venera 来源库）：
- 名称：任意，如“我的漫画源”
- URL：https://cdn.jsdelivr.net/gh/3176289965f-ai/my-venera-sources@main/index.json

使用方法（Hentai-Park 来源库）：
- 名称：Xiang 的成人漫画源（Hentai-Park）
- URL：https://cdn.jsdelivr.net/gh/3176289965f-ai/my-venera-sources@main/hentai-park-index.json
- 文件：`hentai-park-index.json`（仓库索引）+ 12 个 `*-park.js` 插件（无遮韩漫、MANHUA18、漫蛙、鸟鸟韩漫、酸奶漫画、H-Comic、jcomic、热辣漫画、漫小肆、hitomi.la、漫蛙吧、18漫画；Hentai-Park 的 `Park.register` 格式，和 Venera 的 `.js` 不是同一个文件，不能混用）。
- 在 Hentai-Park 里：我的 → 站点 → 添加站点，输入上面这个 URL 安装。
- 注意：两个库的索引文件不同，Venera 用 `index.json`，Hentai-Park 用 `hentai-park-index.json`，不要贴错地址。
