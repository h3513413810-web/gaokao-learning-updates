# 重庆高考学习 · 在线内容更新发布说明

## APP 怎么检查更新（已从安装包内代码核对）
- APP 设置里填一个「更新服务器地址」（基地址，不要带 /version.json）。
- 点「检查更新」后，APP 请求 `{更新服务器地址}/version.json`。
- version.json 字段：
  - `contentVersion`：内容版本，如 `2027.01.15`。必须大于 APP 当前内容版本（内置 `2026.12.31`）才会下载更新包；相等或更小显示「已是最新版本」。
  - `packUrl`：内容包 JSON 的完整 https 地址。
  - `sha256`：内容包文件原文的 SHA-256（小写十六进制）。校验不过 APP 会放弃更新、继续用当前版本，进度不受影响。
  - `minAppVersion`：需要的最低 APP 版本。大于手机里的 APP 版本时，APP 不下内容包，改显示 `apkUrl` 的新版下载入口。
  - `apkUrl`：新版 APK 下载地址（大版本更新时填）。
- 内容包 JSON 字段（当前 APP 实际会用的）：
  - `version`：与 version.json 的 contentVersion 一致。
  - `note`：更新后显示的一句话说明。
  - `announcement`：显示在首页的公告（空字符串则不显示）。
  - `extraVocab`：新增单词数组，每项 `{w, phonetic, pos, meaning, example}`，会自动并入每日单词（与内置词重名会被跳过）。
  - 注意：当前版本内容包只能加公告和单词；加新课程/新题型需要先升级 APP 本体支持，不能只靠内容包。
- 更新成功后旧内容包保留一份，设置里可「回退到上一个内容版本」。进度、错题、单词本、成绩目标都不受更新影响。

## 推荐发布路线：GitHub 公开仓库 + jsDelivr 国内可达镜像
- 仓库里只放本目录的 `version.json` 和 `packs/`（课程内容本身，无任何个人进度数据）。
- 更新服务器地址填：`https://fastly.jsdelivr.net/gh/<GitHub用户名>/<仓库名>@main`
- packUrl 用另一个镜像域名做冗余：`https://gcore.jsdelivr.net/gh/<GitHub用户名>/<仓库名>@main/packs/pack-<版本>.json`
- 两个域名都返回 `Access-Control-Allow-Origin: *`（已实测响应头），APP 跨域读取没问题。
- jsDelivr 对分支有缓存（约 12–24 小时）。发布新版后如需立即生效，访问一次 `https://purge.jsdelivr.net/gh/<用户名>/<仓库名>@main/version.json` 刷新缓存；内容包用带版本号的新文件名，天然避开旧缓存。

## 发布一个新内容包的步骤
1. 复制 `packs/pack-2026.12.31.json` 为新文件，如 `packs/pack-2027.01.15.json`，改 `version`、`note`、`announcement`、`extraVocab`。
2. 计算新包的 SHA-256：`sha256sum packs/pack-2027.01.15.json`
3. 更新 `version.json`：`contentVersion` 改为新版本，`packUrl` 指向新包文件，`sha256` 填上一步的值。
4. 把 `version.json` 和新包一起提交推送到仓库。
5. 刷新 jsDelivr 缓存（见上），然后在弟弟手机 APP 设置里点「检查更新」验证：应显示「已更新到内容版本 …」，进度不变。

## 第一次开通时弟弟手机要测的
1. 不挂 VPN，APP 设置里填更新服务器地址，点「检查更新」。
2. 显示「已是最新版本」= 国内直连通了（模板版本与内置相同，这是预期结果）。
3. 显示「网络连不上更新服务器」= 这条路线在他网络下不通，换备用路线（腾讯云 CloudBase 静态托管，或 2027-01-28 后挂到现有 Netlify 站点路径下），不要让他反复重试或挂 VPN。
