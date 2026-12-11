# 《萨拉萨尔宅邸惊魂》简体中文汉化

《The Horror Of Salazar House》Steam Windows 64 位版的非官方简体中文补丁。此版本为 **0.1.0-rc.2 公开测试版**，包含 967 条中文文本，覆盖主篇、前传《伊莉莎之梦》、菜单和设置、物品与交互、书页以及结局文字。标题画面也已汉化。

## 下载

- [下载图形安装包 ZIP](https://github.com/newbility/The_Horror_Of_Salazar_House_CN/releases/download/v0.1.0-rc.2/SalazarHouseCN-0.1.0-rc.2.zip)（532,713 字节，约 520 KiB）
- [SHA-256 校验文件](https://github.com/newbility/The_Horror_Of_Salazar_House_CN/releases/download/v0.1.0-rc.2/SalazarHouseCN-0.1.0-rc.2.zip.sha256) · [发布页与版本说明](https://github.com/newbility/The_Horror_Of_Salazar_House_CN/releases/tag/v0.1.0-rc.2)

下载后请预留 **126 MiB** 可用空间，供差分解码、文件备份与提交使用。安装完成后额外占用约 **56 MiB**，包含原版备份。

## 安装、升级与恢复

1. 退出游戏并完整解压 ZIP。已有 rc.1 时，先用 rc.1 安装器恢复原版，再安装 rc.2。
2. 运行 `SalazarHouseCN-Installer.exe`。点「浏览」选择游戏目录，也可手动输入或粘贴。该目录中应有 `The Horror of Salazar House.exe`。
3. 先点「检查状态」，再点「安装汉化」。如果安装目录提示无写入权限，可关闭安装器后以管理员身份重新打开。
4. 从 Steam 正常启动游戏。如果还显示其他语言，在游戏设置中选择「简体中文」。它位于原 English 的选项位置。
5. 如需还原，先退出游戏，再用同版本安装器对同一目录点击「恢复原版」。在确认恢复成功前，请保留游戏目录中的 `.SalazarHouseCN` 备份。

补丁沿用原版存档路径和格式。安装与恢复只处理清单中的游戏文件，游戏语言选项通过游戏设置自行切换。

## 兼容性和反馈

实测基线是 Steam AppID `1405440`、Build `10158939` 的 Windows 64 位版本。安装器核对需要修改的文件、相关场景和 Unity/Mono 运行依赖。版本号或无关文件有差异时，必要资源及依赖校验通过仍可安装。

若显示「兼容性未知」，只有可验证的未知来源才会出现试装选项。接受风险后，安装器先在临时目录生成差分结果并核对目标长度和 SHA-256，再备份、提交。未知版本可能出现漏译、显示异常、无法启动或存档兼容问题。缺少关键依赖、差分结果不匹配或无法可靠恢复时，安装器会拒绝操作。

如遇安装或恢复失败，在安装器里点击「检查状态」并导出报告。反馈时附上报告、游戏版本及问题截图，遇到排版问题请注明分辨率和场景。[提交问题](https://github.com/newbility/The_Horror_Of_Salazar_House_CN/issues)

## rc.2 更新

- 黑书和两版作者附注撤去深色底板，淡化原有装饰字，保留页线与书缝。黑书最后一页的字面换行标记已清除。
- 存档确认、六种「游戏结束」画面及共用「跳过」提示改用对齐的细描边，减少亮背景上的文字重影。

## 验证范围

在同版 Steam 游戏的隔离副本中，使用 960×720、640×480 和 1280×800 抽检黑书翻页、作者附注、存档确认、游戏结束及结局跳过示例。另验证了图形安装、恢复以及原版与汉化版的本地存档双向读取。未知资源、损坏载荷及中断保护使用构造样本验证。

完整剧情分支、真实 Steam 云同步往返、成就、其他商店及其他发行版本未验证。

## 版权与免责声明

1. 本补丁仅供学习与交流使用，不得用于任何商业用途，请在已购买正版游戏的前提下使用。
2. 游戏文本及资源的版权归开发者/发行商所有；中文译文采用 CC BY-NC-SA 4.0；字体使用 Fusion Pixel Font 12 px 简体中文等宽字形，遵循 SIL Open Font License 1.1。如有侵权，请联系移除。
3. 本汉化包为非官方汉化程序，对于使用汉化包而造成的任何损失，本人不负任何责任。
4. 您肯定已经详细阅读并已理解本协议，并同意严格遵守免责声明的各条款和条件。如不同意，请勿使用。

译文协议适用于本项目新增的中文译文。原游戏由 Maldo19 开发、Torture Star Video 发行，汉化项目由 newbility 发布。安装包附字体、xdelta3 及其依赖的许可和来源信息。[署名与许可范围](NOTICE.md) · [Steam 商店](https://store.steampowered.com/app/1405440/The_Horror_Of_Salazar_House/)

## 实机截图

![中文标题与主菜单](screenshots/title.png)

![语言与游戏设置](screenshots/settings.png)

![存档确认与细描边](screenshots/save-confirmation.png)

![黑书的原有装饰字淡化效果](screenshots/black-book.png)
