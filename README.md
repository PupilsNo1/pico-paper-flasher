# 小纸 Pico 自用固件刷机页

在线地址：https://pupilsno1.github.io/pico-paper-flasher/

本仓库只放刷机页面、v318 固件文件和使用说明书，不包含源码。

- “保留设置刷机 / 升级”：写入 0x0 起始的 bootloader + 分区表，以及 0xE000 起始的 phy_init + 应用，跳过 NVS；
- “全新刷机 / 清空设置”：写入完整固件，覆盖 NVS。

本固件基于 MindReset 的 [read_pico_firmware](https://github.com/MindReset/read_pico_firmware) 修改，遵循 Apache-2.0；第三方组件和字体的许可请查看完整源码包。

v318 更新（v313–v318）：阅读背景和墨量随字体记忆；四向边距可单边或联动调节；字体调节器恢复内侧字重条并显示当前/常规字重与十格精度条，字重100..900；行距/段距范围与工具卡统一；修复关闭工具栏后字重回退；开机默认显示书架“在读”页，无在读图书时显示“全部”页；调节条增加触摸缓冲，避免调墨/字重时误触“翻页特效”；随固件附带 v318 使用说明书

刷机前请阅读本页附带的《使用说明书》（manual-v318.pdf / manual-v318.docx）。本页需要 Chrome/Edge（电脑）或安卓 Chrome + USB OTG；iPhone/iPad 不支持 Web Serial。
