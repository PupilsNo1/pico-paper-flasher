# 小纸 Pico 自用固件刷机页

在线地址：https://pupilsno1.github.io/pico-paper-flasher/

本仓库只放刷机页面、v332 固件文件和使用说明书（基础版 v318），不包含源码。

- “保留设置刷机 / 升级”：写入 0x0 起始的 bootloader + 分区表，以及 0xE000 起始的 phy_init + 应用，跳过 NVS；
- “全新刷机 / 清空设置”：写入完整固件，覆盖 NVS。

本固件基于 MindReset 的 [read_pico_firmware](https://github.com/MindReset/read_pico_firmware) 修改，遵循 Apache-2.0；第三方组件和字体的许可请查看完整源码包。

v332 更新（v319–v332）：书架目录索引：TF 卡 1 MB 以上 TXT 索引未完成时显示虚线，完成后仅局部刷新为实线，其他书显示实线；新增「建立索引」与后台单遍索引、候选池复用，传书返回或关闭 U 盘后自动排队，缓存支持失效重建与孤儿清理；修复《隐墙》等 EPUB 因 ZIP 路径含冒号打不开的问题；书架长按「背面」按钮加大并移除「取消」；阅读进度取消字号 4 的倍数限制；章节切换提前预取下一章正文和摘录并延后进度落盘，减少换章等待；修复热点/传书后书架刷新与后台任务退出竞态。

刷机前可参考本页保留的基础版《使用说明书》（manual-v318.pdf / manual-v318.docx）；v332 新功能见上方更新说明。本页需要 Chrome/Edge（电脑）或安卓 Chrome + USB OTG；iPhone/iPad 不支持 Web Serial。
