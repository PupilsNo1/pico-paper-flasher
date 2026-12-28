# 小纸 Pico 自用固件刷机页

在线地址：https://pupilsno1.github.io/pico-paper-flasher/

本仓库只放刷机页面和 v312 固件文件，不包含源码。

- “保留设置刷机 / 升级”：写入 0x0 起始的 bootloader + 分区表，以及 0xE000 起始的 phy_init + 应用，跳过 NVS；
- “全新刷机 / 清空设置”：写入完整固件，覆盖 NVS。

本固件基于 MindReset 的 [read_pico_firmware](https://github.com/MindReset/read_pico_firmware) 修改，遵循 Apache-2.0；第三方组件和字体的许可请查看完整源码包。

v312 更新：移除不可达 demo 页与死代码，修复关机 EPD MODE 漏电；传书返回时顶部显示“返回中”；锁屏后关机选项改为 10 分钟；摘录支持跨页、查看全文、松手后操作条；锁屏/关机封面页精简按钮并显示操作状态；WiFi 网页统一文件管理并支持图书重命名；阅读浅睡定时唤醒改为 4 秒

刷机前请阅读完整包内的《刷机说明》《注意事项》。本页需要 Chrome/Edge（电脑）或安卓 Chrome + USB OTG；iPhone/iPad 不支持 Web Serial。
