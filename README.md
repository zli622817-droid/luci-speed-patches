# LuCI Speed Patches

面向 OpenWrt / ImmortalWrt **ucode 后端** LuCI 的一组后台提速补丁。目标是在不改变界面功能的前提下，减少 fork 进程、重复探测和首屏阻塞，让 LuCI 后台响应更快、更省设备 CPU。

## 适用基线

- ImmortalWrt 26.10 / OpenWrt ucode 后端（`feeds/luci`，baseline: `immortalwrt/luci` master）
- 补丁按通用逻辑整理，已剥除特定机型的专属代码；移植到其他版本时请按上下文核对。

## 提速思路

### 1. 后端：减少 fork 进程与重复探测

| 文件 | 优化 |
| --- | --- |
| `modules/luci-base/root/usr/share/rpcd/ucode/luci` | CPU 使用率由每次 `top -n1 \| awk` 改为直接读 `/proc/stat` 两次采样差分计算，避免 fork top/awk。 |
| `modules/luci-base/root/usr/share/rpcd/ucode/luci` | hostapd / wpa_supplicant / dnsmasq / odhcpd / ipset / netifd 等静态特性探测结果做进程内缓存，以已安装包与二进制的 `mtime+size` 作为缓存键；包未变化就不再重复跑探测命令。 |
| `modules/luci-base/ucode/dispatcher.uc` | ubus / uci 连接改为首次 `dispatch` 时惰性初始化，非必要请求不再提前建连。 |
| `modules/luci-base/ucode/dispatcher.uc` | 菜单索引缓存改为临时文件写入 + `rename` 原子替换，写失败清理临时文件，避免缓存文件被写坏。 |

### 2. 接口与静态资源缓存

| 文件 | 优化 |
| --- | --- |
| `modules/luci-base/ucode/controller/admin/index.uc` | 翻译（translations）接口生成 ETag 并带 `Cache-Control`，客户端命中返回 `304`；翻译 JSON 攒满 256 条再分块写出，减少零碎写。 |
| `themes/luci-theme-bootstrap/ucode/template/themes/bootstrap/header.ut` | `cbi.js`、translations 等静态资源带版本号查询参数 `?v=<luciversion>`，版本不变走浏览器缓存。 |
| `collections/luci-light/Makefile` | luci-light 集合补上 `uhttpd-mod-ucode` 依赖，保证 ucode 后端可用。 |

### 3. 前端：首屏减负

| 文件 | 优化 |
| --- | --- |
| `modules/luci-mod-status/htdocs/luci-static/resources/view/status/index.js` | 状态页支持 `deferFirstLoad` 延迟加载：首屏先加载非延迟面板，重面板随后异步加载并淡入。 |
| `modules/luci-mod-status/htdocs/luci-static/resources/view/status/include/40_dhcp.js` | DHCP 租约面板标记 `deferFirstLoad`，首屏不阻塞加载。 |

## 文件清单

```
patches/
└── 01-luci-speed.patch
```

补丁内共修改 7 个文件，路径均相对于 `feeds/luci/`。

## 应用补丁

在 OpenWrt / ImmortalWrt 源码根目录、且 feeds 已安装后执行：

```sh
./scripts/feeds install -a
patch -p1 -d feeds/luci < patches/01-luci-speed.patch
```

检查是否能干净打上（不写盘）：

```sh
patch -p1 -d feeds/luci --dry-run < patches/01-luci-speed.patch
```

## 回滚

```sh
patch -p1 -d feeds/luci -R < patches/01-luci-speed.patch
```

## 备注

- 补丁只优化 LuCI 后台链路，不内置代理、主题或驱动。
- 若 LuCI 上游版本差异较大导致上下文不符，`patch` 会提示偏移或失败，请按对应文件手动合并改动。