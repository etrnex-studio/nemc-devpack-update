# nemc-devpack-update
[!!非官方!!] 我的世界中国版开发者启动器更新渠道

更新信息渠道来源于官方 本仓库仅对合法公开信息进行搬运
下载链接也来自官方url 不会分发任何官方文件

如有侵权请联系 wuming233qwq@163.com

---

## 仓库简介

欢迎使用由社区自动维护的 **Minecraft 中国版开发包（ModPC / 开发者启动器）元数据镜像仓库**！

- 后台同步机器人（`nemc-devpack-bot`）会定时巡检网易官方更新接口，**仅在版本清单或渠道指针实际发生变化时**提交新的记录，绝不刷无意义的空 commit。
- 每次更新都会经过结构完整性、MD5 格式、官方 CDN 白名单（`g79.gdl.netease.com` / `x19.gdl.netease.com`）以及 `HEAD` 可达性探活校验，尽量保证这里列出的版本都是「拿到就能下、下了能校验」的可用版本。

## 文件结构一览

```text
.
├── README.md
└── data/
    ├── modpc/
    │   └── channels.json                 # 【推荐首选】结构化 ModPC (Haldra Win64) 渠道与可用版本清单
    ├── pack-setting/
    │   ├── manifest.json                 # 顶层总索引（最新 SHA-256、官方原始渠道指针、最近 30 次快照）
    │   ├── latest.json                   # 官方 sdkclient_full_patchlist 规范化全量原始镜像
    │   ├── changelog.json                # 最近 50 次版本增删改与渠道切换日志
    │   └── history/
    │       └── <timestamp>-<sha8>.json   # 历史全量快照归档
    └── cpp-client-info/
        ├── latest.json                   # 官方 cpp-game-client-info 最新载荷
        └── history/
            └── <timestamp>-<sha8>.json   # 历史快照归档
```

## ModPC 轨道说明（`data/modpc/channels.json`）

如果你正在开发或使用第三方启动器 / 工作台工具（如 NEMC-Dev-WorkBench），**推荐直接读取 `data/modpc/channels.json`**，无需自己从几百条原始实体里人工筛选架构与渠道：

| 轨道（`tracks`） | 说明 | 对应官方渠道指针 | 保留策略 |
| --- | --- | --- | --- |
| `stable` | **正式版轨道**（Win64 Haldra `netease_mcs_*`） | `stable_new_haldra_x64`（最新正式版）、`stable_haldra_x64`（上一正式版） | 按版本号降序排列，默认保留**至少 3 个**（上限 10 个）经 CDN 探活可用的最新版本 |
| `beta` | **测试版轨道**（Win64 Haldra `netease_release2_*`） | `beta_haldra_x64`（官方当前 Beta 指针） | 按版本号降序排列，默认保留**至少 3 个**（上限 10 个）经 CDN 探活可用的最新版本 |
| `launcher_x64` | **64 位启动器轨道** | `PCLauncher_x64`（自动从 URL 提取真实版本号） | 跨次同步累积历史版本，避免单一固定键被覆盖 |

每个版本条目都会明确标注以下字段，开箱即用：
- `version`：版本号（如 `3.10.0.467018`）
- `track`：所属轨道（`stable` / `beta` / `launcher_x64`）
- `active_channels`：当前官方有哪些渠道指针正指向该版本（如 `["stable_new_haldra_x64"]`）
- `patch_url` / `md5` / `size`：官方 CDN `patch.json` 地址、MD5 摘要与包体大小（字节）
- `available` / `http_status` / `last_checked_at`：最近一次 CDN `HEAD` 探活状态
- `first_seen_at` / `in_current_upstream`：首次收录时间及是否仍在当前上游全量清单中（即使官方后续下架旧版，历史可用版本仍会保留在轨道里方便回退）

> 提示：如需兼容更早期的 Win64 OGL（3.8）或 Win32 OGL（3.4/3.5）版本，可查看 `data/modpc/channels.json` 末尾的 `legacy_channels` 或直接查阅 `data/pack-setting/latest.json`。

## 快速使用示例

### 1. 使用 `curl` + `jq` 查看当前推荐版本与可用列表

```bash
# 获取 ModPC 结构化轨道清单
curl -sSL https://raw.githubusercontent.com/etrnex-studio/nemc-devpack-update/main/data/modpc/channels.json | jq '{
  active: .active_channels,
  stable_top3: [.tracks.stable.versions[] | select(.available) | .version][:3],
  beta_top3: [.tracks.beta.versions[] | select(.available) | .version][:3]
}'
```

### 2. 在 Python / JS 工具中读取并校验

```python
import urllib.request, json

url = "https://raw.githubusercontent.com/etrnex-studio/nemc-devpack-update/main/data/modpc/channels.json"
data = json.loads(urllib.request.urlopen(url, timeout=15).read().decode("utf-8"))

# 获取最新正式版与测试版的 patch.json 信息
stable_versions = [v for v in data["tracks"]["stable"]["versions"] if v["available"]]
beta_versions = [v for v in data["tracks"]["beta"]["versions"] if v["available"]]

print("最新正式版:", stable_versions[0]["version"], stable_versions[0]["patch_url"])
print("可用正式版列表:", [v["version"] for v in stable_versions[:3]])
print("可用测试版列表:", [v["version"] for v in beta_versions[:3]])
```

拿到 `patch_url` 后，直接从官方 CDN 拉取 `patch.json` 并按其中的文件清单下载、使用 `md5` 与 `size` 做完整性校验即可。

## 变更追踪与历史回溯

- 想查看每次更新到底动了哪些渠道或版本号，可以直接看 `data/pack-setting/changelog.json`。
- 想回溯某一天完整未裁剪的官方配置，可在 `data/pack-setting/manifest.json` 的 `history` 数组中找到对应 `data/pack-setting/history/*.json` 快照路径。
