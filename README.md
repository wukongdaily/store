# store
此项目用于存储 [ImmortalWrt-ImageBuilder](https://github.com/wukongdaily/ImmortalWrt-ImageBuilder) 仓库以外的第三方软件包。
本仓库的 IPK 文件来自多个项目，版权归原作者，见 README 列表。


| 软件名称                  | 简介 / 功能描述                        | 来源 / 项目地址                                                                           |
| --------------------- | -------------------------------- | ----------------------------------------------------------------------------------- |
| luci-app-run        | 软件安装器             | [wukongdaily/luci-app-run](https://github.com/wukongdaily/luci-app-run)                 |
| luci-app-store        | iStore应用商店(0.1.30-1)             | [linkease/luci-app-store](https://github.com/linkease/istore)                 |
| luci-app-quickstart   | iStore首页和网络向导                  | [linkease/luci-app-quickstart](https://github.com/linkease/nas-packages-luci/tree/main/luci/luci-app-quickstart)
| luci-app-unishare             | 统一文件共享(linkease/nas-packages-luci) | [webdav共享](https://github.com/linkease/nas-packages-luci/tree/main/luci/luci-app-unishare)                      |
| luci-app-amlogic             | 晶晨宝盒(仅限ARM-64平台) | [ophub/luci-app-amlogic](https://github.com/ophub/luci-app-amlogic)                       |
| luci-app-adguardhome  | 本地 DNS 去广告解决方案                   | [AdGuardTeam/AdGuardHome](https://github.com/AdguardTeam/AdGuardHome)               |
| luci-app-advancedplus | 高级设置                   | [sirpdboy/luci-app-advancedplus](https://github.com/sirpdboy/luci-app-advancedplus)                                                                 |
| luci-app-netwizard    | 网络配置向导插件                          | [sirpdboy/luci-app-netwizard](https://github.com/sirpdboy/luci-app-netwizard)                                                                 |
| luci-app-partexp      | 分区扩容插件         | [sirpdboy/luci-app-partexp](https://github.com/sirpdboy/luci-app-partexp)                             |
| luci-theme-kucat      | 酷猫主题                  | [sirpdboy/luci-theme-kucat](https://github.com/sirpdboy/luci-theme-kucat)                 |
| luci-app-taskplan             | 任务计划 |[sirpdboy/luci-app-taskplan](https://github.com/sirpdboy/luci-app-taskplan)|
| luci-app-watchdog      |  openwrt看门狗                 | [sirpdboy/luci-app-watchdog](https://github.com/sirpdboy/luci-app-watchdog)                 |                                                                 |
| luci-app-turboacc     | TurboACC 网络加速器（集成BBR、shortcut）   | [chenmozhijin/turboacc](https://github.com/wukongdaily/store/tree/master/run/x86/luci-app-turboacc) |
| luci-app-mosdns                | 高性能 DNS 分流器，支持 DoH/DoQ 等         | [sbwml/luci-app-mosdns](https://github.com/sbwml/luci-app-mosdns)                     |
| luci-app-nekobox               | 代理工具      | [Thaolga/luci-app-nekobox](https://github.com/Thaolga/openwrt-nekobox)       |
| luci-app-nikki                 | 代理工具               | [nikkinikki-org/nikki](https://github.com/nikkinikki-org/OpenWrt-momo)                                                                     |
| luci-app-momo                 | 代理工具               | [nikkinikki-org/momo](https://github.com/nikkinikki-org/OpenWrt-momo)                                                                     |
| luci-app-passwall2             | 代理工具           | [Openwrt-Passwall/openwrt-passwall2](https://github.com/Openwrt-Passwall/openwrt-passwall2)       |
| luci-app-ssr-plus              | 代理工具                | [coolsnowwolf/luci-app-ssr-plus](https://github.com/fw876/helloworld) |
| clashoo              | 代理工具                | [kenzok8/openwrt-clashoo](https://github.com/kenzok8/openwrt-clashoo) |
| tailscale             | ZeroTier 类似的 VPN 工具，基于 WireGuard | [tailscale/tailscale](https://github.com/tailscale/tailscale)                       |
| luci-app-lucky           | Lucky大吉,软硬路由公网神器,ipv6/ipv4 端口转发,反向代理 | [程序 gdy666/lucky](https://github.com/gdy666/lucky) [ipk仓库](https://dl.openwrt.ai/packages-24.10/aarch64_cortex-a53/kiddin9/)                      |
| luci-app-gecoosac           | 集客AC                | [lwb1978/openwrt-gecoosac](https://github.com/lwb1978/openwrt-gecoosac) |
| luci-app-easytier             | 组网 | https://github.com/EasyTier/luci-app-easytier                       |
| luci-app-uninstall             | 高级卸载1.1.8 | [用于彻底卸载插件 点这里出处](https://www.bilibili.com/video/BV1dK1xBVEHF)                     |
| luci-theme-aurora      | 极光主题 0.11                 | [eamonxg/luci-theme-aurora](https://github.com/eamonxg/luci-theme-aurora)                 |
| luci-theme-carbon      | Carbon主题                 | [mrjoechen/luci-theme-carbon](https://github.com/mrjoechen/luci-theme-carbon/releases)    
| luci-app-bandix      | Bandix流量监控 0.11                 | [timsaya/luci-app-bandix](https://github.com/timsaya/luci-app-bandix)                 |
| luci-app-rtp2httpd      |  IPTV 流媒体转发服务器                 | [stackia/rtp2httpd](https://github.com/stackia/rtp2httpd)                 |
| luci-app-tailscale-community      |  Tailscale (Community)                 | [Tokisaki-Galaxy/luci-app-tailscale-community](https://github.com/Tokisaki-Galaxy/luci-app-tailscale-community)                 |
| luci-app-quickfile      |  轻量级 OpenWrt/LuCI 网页文件管理器                 | [sbwml/luci-app-quickfile](https://github.com/sbwml/luci-app-quickfile)                 |

## 如何集成到AutoBuildImmortalWrt
https://github.com/wukongdaily/AutoBuildImmortalWrt/discussions/209
## ❤️其它GitHub Action项目推荐🌟 （建议收藏）⬇️

- ### [一键生成docker离线镜像] 🆕
- https://github.com/wukongdaily/DockerTarBuilder<br>
- ### [OpenWrt/Armbian IMG安装器ISO] 🆕
- https://github.com/wukongdaily/img-installer

## 25.12.x 相关仓库
[25.12.x 相关仓库 ](https://github.com/wukongdaily/apk)
