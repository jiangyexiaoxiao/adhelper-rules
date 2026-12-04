# 广告小帮手 云端规则与更新分发仓

这个仓库是 App 的**运行时分发目录**，不是源码仓库。App 通过 HTTPS 读取根目录下的 JSON；这里没有图片、测试截图或测试记录。

## 当前链路

- App 版本清单第一源是官网：`https://37kzviu0cvn1jof20zi.traesite.cn/app_manifest.json`
- 官网不可用时，App 回退到本仓库的 GitHub raw，再回退 jsDelivr / fastly。
- 规则清单默认也从官网根地址读取；官网目前没有规则文件，会 404 后回退到本仓库 raw。因此**规则体的真实来源仍是本仓库**。

## 文件说明

| 文件 | 作用 | 路径要求 |
|---|---|---|
| `app_manifest.json` | App 版本清单：`version`、`version_code`、`download_url`、`site_url`、`note`。设置页“检查 App 更新”读取。 | 必须在根目录，App 按固定文件名请求 |
| `rules_manifest.json` | 规则清单：版本、规则体文件名、SHA-256、字节数、最低 App 版本。 | 必须在根目录 |
| `rules_override.json` | 真正的云端规则体，当前 `0.17.00`，6 条规则，18,555 字节。 | 必须在根目录；`rules_manifest.file` 是相对文件名，不能带目录 |
| `AdHelper-0.17.xx.apk` | 当前与历史版本安装包（含 0.17.00 / 0.17.01 / 0.17.02 / 0.17.03），用于回滚、备查和旧清单的下载地址。 | 保留在根目录，移动会让旧版本下载链接失效 |
| `README.md` | 本说明 | — |

当前 `app_manifest.json` 指向本仓库 `AdHelper-0.17.03.apk` 的 jsDelivr 地址；官网清单仍是第一源，本仓库是回退源。

## 为什么根目录是扁平的

App 的地址拼接规则是 `base + "/" + 固定文件名`，例如：

- `https://raw.githubusercontent.com/jiangyexiaoxiao/adhelper-rules/main/app_manifest.json`
- `https://raw.githubusercontent.com/jiangyexiaoxiao/adhelper-rules/main/rules_manifest.json`
- `https://raw.githubusercontent.com/jiangyexiaoxiao/adhelper-rules/main/rules_override.json`

把清单或规则体挪进子目录会直接打断所有已安装版本的更新检查。历史 APK 也保留根路径，避免旧版本的 `download_url` 失效。**这个仓库不按普通项目目录整理，按“接口路径”整理。**

## 更新流程

### 规则更新

1. 修改 `rules_override.json`，同步改 `version`。
2. 在源码仓库 `publish/` 下运行 `python make_release.py`，生成新的 `rules_manifest.json`（含 SHA-256 和字节数）。
3. 把 `rules_manifest.json` 与 `rules_override.json` 复制到本仓库根目录。
4. commit + push 到 `main`。
5. App 点“检查规则更新”验证版本、SHA-256 和规则条数。

### App 版本更新

1. 构建新 APK，上传官网 `download/`；若官网暂不可用，至少把 APK 放到本仓库根目录，并把清单指向 jsDelivr。
2. 更新官网 `app_manifest.json` 和首页版本号。
3. 同步本仓库 `app_manifest.json`，作为官网失败时的回退清单。
4. 旧 APK 不要删，保留回滚能力。

## 注意

- 不要把源码、截图、UI dump、测试日志放进这个仓库；它们属于 `AdHelperApp` 的 `docs/testing/`。
- 不要移动三个 JSON 或历史 APK 的位置。
- 修改 JSON 后必须保证 `rules_manifest.version`、`rules_override.version` 一致，SHA-256 和 `size` 对得上，否则 App 会拒收。

