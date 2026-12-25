# 小纸 Pico 自用固件刷机页

在线地址：https://pupilsno1.github.io/pico-paper-flasher/

本仓库只放刷机页面和 v305 固件文件，不包含源码。

- “保留设置刷机 / 升级”：写入 0x0 起始的 bootloader + 分区表，以及 0xE000 起始的 phy_init + 应用，跳过 NVS；
- “全新刷机 / 清空设置”：写入完整固件，覆盖 NVS。

本固件基于 MindReset 的 [read_pico_firmware](https://github.com/MindReset/read_pico_firmware) 修改，遵循 Apache-2.0；第三方组件和字体的许可请查看完整源码包。

v305 更新：阅读背景（即时切换、墨量 0–100 可调、十格显示，非默认背景去页眉/页脚分割线）；WiFi 传书修复并支持封面/背景上传、重命名和删除；封面选择可预览或直接应用；上传保持原文件名；透明锁屏 Locked 留白缩小

刷机前请阅读完整包内的《刷机说明》《注意事项》。本页需要 Chrome/Edge（电脑）或安卓 Chrome + USB OTG；iPhone/iPad 不支持 Web Serial。
