# AX3000T 固件自助编译面板

> 建立：2026-11-30。用途：在 GitHub 网页上**点选套餐 + 勾插件 → Run**，自动编译并发布固件。
> 内核随套餐自动固化，不需要（也不允许）手选——这是"不能编译错误"的第一道保障。

---

## 一、它怎么工作

你在 GitHub Actions 页只操作**一个**入口 workflow：`AX3000T 固件自助编译面板`。

```
点 Actions → 选「AX3000T 固件自助编译面板」→ Run workflow
   → 下拉选套餐（4 选 1）
   → 勾选临时插件（可多选，也可一个都不勾）
   → Run
   → 自动编译 → 自动发 Release（只发一个能刷机的固件）
```

面板把选择转成参数，分派给 4 个底层编译流程。**4 个底层的编译主体一行没改**，都是你之前编过、刷过、验证成功的那 4 套，只是加了一个"参数接口 + 临时插件闸门"。

---

## 二、内核固化表（已按你的要求锁死）

| 选的套餐 | 源码 | 内核（自动固化） | 包管理 | 说明 |
|---|---|---|---|---|
| lede-612pw | coolsnowwolf/lede master | **6.12** | opkg | passwall 六件套，最新正式版 |
| lede-612-homeproxy | coolsnowwolf/lede master | **6.12** | opkg | homeproxy 版 |
| lede-612-minimal | coolsnowwolf/lede master | **6.12** | opkg | 纯净版，无插件、空间最大 |
| immortalwrt-24105 | immortalwrt/immortalwrt v24.10.5 | **6.6** | opkg | 六插件版 |

面板里**没有内核下拉框**——选了套餐，内核就跟着定死，你没法选错。

> 关于"24.10.5 后期能不能上 6.12"：已查过源码，24.10.5 分支只有 `patches-6.6`/`files-6.6`，没有 6.12 的补丁目录。硬改要跨分支搬一套内核补丁，还要重调 musl 补丁、zram 符号、ttyd ABI，**第一版不做**。等你后期想试，我单独验证能编过、能启动，再作为独立套餐加进来，绝不塞进现在这套糊弄。

---

## 三、4 个套餐各装了什么

| 套餐 | 主要插件 |
|---|---|
| lede-612pw | passwall(sing-box+geoview+chinadns-ng)、Argon、BBR、定时重启、ttyd、DDNSTO、动态DNS、UPnP、IP/MAC绑定、限速、负载均衡 |
| lede-612-homeproxy | homeproxy、sing-box、Argon、BBR、定时重启、vlmcsd |
| lede-612-minimal | 只有基础 LuCI，啥都不装 |
| immortalwrt-24105 | passwall、Argon、BBR、定时重启、ttyd、zram（opkg + dllkids 源） |

固定项（各套沿用原样）：LAN 默认 `192.168.31.1`、root/WiFi 密码走 Actions secrets、Argon 内置壁纸、BBR 开机自启、Release 只发一个 sysupgrade 固件。

---

## 四、临时插件怎么勾（方案 A：勾选清单）

GitHub 手动触发界面**没有"多选下拉框"这个控件**，只有单选下拉和勾选框。所以"下拉勾选清单"落地为一组**勾选框**（可同时勾多个）——这是 GitHub 能做到的最接近形式。

勾选框清单（12 项）：

| 勾选框 | 实际包名 | 说明 |
|---|---|---|
| ttyd 网页终端 | luci-app-ttyd | 网页终端 |
| autoreboot 定时重启 | luci-app-autoreboot | 定时重启 |
| BBR 加速 | kmod-tcp-bbr | 拥塞控制 |
| Argon 主题 | luci-theme-argon | 主题 |
| DDNSTO 远程控制 | luci-app-ddnsto | 远程控制 |
| 动态 DNS | luci-app-ddns, ddns-scripts | DDNS |
| UPnP | luci-app-upnp, miniupnpd-nftables | UPnP（nftables 变体，匹配 fw4） |
| IP/MAC 绑定 | luci-app-arpbind | 绑定 |
| IP 限速 | luci-app-eqos | eqos |
| 多线负载均衡 | luci-app-mwan3, mwan3 | mwan3 |
| zram 内存压缩 | zram-swap, kmod-zram | 内存压缩 |
| 实用工具 | curl, htop, nano, iperf3, tcpdump | 常用工具 |

**一个都不勾 = 套餐原样编译**（闸门跳过）。

### 三重闸门（守"不能编译错误"）

勾的插件在编译前先过这三关，**任一不过 3 分钟内报错停下，不会烧 6 小时**：

1. **白名单**：只接受上面清单里的包名（杜绝拼错名/乱注入）；
2. **feeds 可用性**：在当前源码的 feeds 里查得到 Makefile 才放行（查不到说明这套源码编不了，defconfig 会静默丢包）；
3. **危险依赖**：xray / openclash / mihomo / clash / passwall2 / homeproxy / turboacc / oaf / mosdns / smartdns 等一律拒绝，连"被依赖偷偷拽进来"也查。

通过后把插件追加进 `.config` 并重新 `make defconfig`，再核对一遍"请求的包真的变成 =y"，确认无误才进正式编译。

> 按你定的方案 A：临时插件**直接并进正式固件**，跟套餐一起发 Release。代价是万一某个临时插件本身编译失败会导致整包失败——所以闸门卡得很严。真要零风险试新插件，以后可以再加"单独测试包"模式（方案 B）。

---

## 五、怎么上传到 GitHub

目录结构（这个文件夹整体上传）：

```
ax3000t-builder-panel/
├── .github/workflows/
│   ├── build-panel.yml              ← 入口面板（你在网页上点的就是这个）
│   ├── _lib-lede-612pw.yml          ← 底层：lede passwall 六件套
│   ├── _lib-lede-612-homeproxy.yml  ← 底层：lede homeproxy
│   ├── _lib-lede-612-minimal.yml    ← 底层：lede 纯净版
│   └── _lib-immortalwrt-24105.yml   ← 底层：ImmortalWrt 24.10.5
├── config/
│   ├── ax3000t-lean-612pw.config
│   ├── ax3000t-lean-612.config
│   ├── ax3000t-lean-minimal.config
│   └── ax3000t-immortalwrt-24105.config
└── README.md
```

上传到你的公开仓库 `huang770101/ax3000t-builder-public`：

1. 把 `.github/` 和 `config/` 两个文件夹拖进仓库网页上传框（保留原目录结构）；
2. 提交后进 **Actions** 标签，左侧应能看到 **AX3000T 固件自助编译面板**；
3. 点进去 → **Run workflow** → 选套餐、勾插件 → **Run**。

首次上传建议**先不勾任何插件、选 lede-612-minimal 跑一次**，确认面板通了，再试带插件的套餐。

### 上传前必须确认（重要）

- **Secrets**：仓库 Settings → Secrets 里要有 `ROOT_PASSWORD`、`WIFI_PASSWORD`（ImmortalWrt 24105 那套需要；没有就单独补，密码不会进仓库文本）。
- **额度**：公开仓库用 Actions 免费额度，单次编译约 5~6 小时，`timeout-minutes: 360` 已设。
- **别推 files/**：含密码哈希的 `files/` 不上传（沿用你既定规矩）。

---

## 六、技术核对记录（已做的自检）

- ✅ 5 个 workflow 全部通过 YAML 语法校验；
- ✅ 面板 4 个 job 用 `if` 按套餐分派，互斥、只跑一个；
- ✅ 4 个底层都加了 `workflow_call` 接口，编译主体零改动；
- ✅ 闸门步骤位于 config 加载之后、下载编译之前；
- ✅ 闸门三重逻辑本地仿真通过（白名单外/危险/feeds 缺失均正确拦截）。

> 说明：文件已在本地生成并自检，但**尚未上传到 GitHub、也未真实触发编译**。真实编译要在上传后跑一次才知道结果——我没法在本地模拟 GitHub 的 6 小时编译环境。首次建议用纯净版空插件验证。
