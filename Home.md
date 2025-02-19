声明:本wiki内容全部译自[原wiki](https://github.com/njthomson/SrvSurvey/wiki).未对原文内容进行任何修改,如有内容疑问请联系原作者,如对译文与原文的翻译错误可以在本仓库提交issues

# SrvSurvey

SrvSurvey 是一款独立的第三方应用程序，专为 [Frontier Developments](https://frontier.co.uk) 开发的[《精英危险》](https://www.elitedangerous.com)设计。它通过覆盖窗口为玩家在多个领域提供屏幕上的辅助:
- **外空生物学:** 追踪生物扫描的位置及下一次扫描所需的距离。追踪你的奖励。
- **物种预测:** 在访问行星之前，查看其上可能存在的有机信号。
- **地面目标跟踪:** 针对经纬度坐标的瞄准引导。
- **守护者遗址:** 通过互动地图追踪已访问区域以及守护者遗迹和结构内物品的位置。
- **拉姆-塔赫助手:** 查看 拉姆-塔赫[Ram-Tah] 任务任务所需的材料，并通过互动地图指引你找到正确的方尖碑
- **探索:** 在扫描时实时查看和追踪探索奖励的价值。追踪行进距离，查看系统地图外的行星详情。
- **搜索工具:** 空间区域勘测指南——围绕中心点的球形勘测及（🚧即将推出🚧）boxel(一种矩形阵列)勘测。
- **人类聚居点地图:** 互动地图展示了建筑物和兴趣点的位置，如警报控制台、数据端口、医疗和电池包等。

### 这一切是如何运作的？
与其他为《精英危险》设计的第三方应用程序类似，SrvSurvey 通过分析游戏在 PC 上运行时生成的日志文件来工作，追踪玩家在不同事件发生时的位置。它利用这些信息在游戏上方渲染覆盖窗口，并随着玩家的移动实时更新。该应用大部分情况下是全自动的，玩家只需启动应用然后正常游戏即可。它会保持隐藏状态，直到被游戏中的事件触发。

![image](https://github.com/njthomson/SrvSurvey/assets/3903773/50b1f530-e618-4939-bcaf-cf4f88afc936)
*有机扫描的覆盖层*
# 安装
SrvSurvey 有两种分发方式:
- **(推荐)** [Windows 应用商店](https://www.microsoft.com/store/productId/9NGT6RRH6B7N)提供官方签名版本。此版本更新频率较低，但质量更高。 
- 一个未签名的构建版本可通过 [GitHub发布页](https://github.com/njthomson/SrvSurvey/releases)获取，且会频繁更新。只需下载.zip 文件并运行 setup.exe 。您需要手动卸载旧版本，但不会丢失之前的设置或调查数据。 
    - 或者，您也可以直接解压并从任意位置运行 `SrvSurvey.exe`
    - 注意：某些防火墙/杀毒软件会阻止您从“下载”文件夹中运行该程序。
# 一般用法:
SrvSurvey 使用多种覆盖窗口，这些窗口会在适当的时候自动出现，比如到达守护者遗迹或扫描生物信号时，并在不再有用时自动关闭。如果不想要特定的窗口，可以在设置中单独禁用它们。

**有关 SrvSurvey 最常见用途，请参阅:**
- **[有机扫描](./Organic-Scanning)**
- **[调查守护者地点](./Surveying-Guardian-Sites)**
- **[拉姆·塔赫任务](./Ram-Tah-Missions)**

SrvSurvey 的主窗口并不是最有趣的部分，但它提供了访问以下功能的途径。此外，它还会显示游戏状态的简要摘要，可以安全地忽略。偶尔查看一下设置是值得的，因为那里有更多默认未启用的功能。

![image](https://github.com/njthomson/SrvSurvey/assets/3903773/b31e4456-68dd-4f1d-816d-2da75eaaa846)

在主窗口上:
- 通过 `Set target` 按钮设置目标经纬度坐标，参见跟踪地面目标。
- 通过 `Sphere limit` 按钮设置球形搜索的中心系统，参见球形搜索。
- 通过 `All Guardian Sites` 查看所有已知的守护者遗迹、结构和信标的表格，[详见此处](./Surveying-Guardian-Sites#finding-ruins-and-structures), 或通过 `Survey Maps` 查看特定地点的勘测地图[详见此处](./Surveying-Guardian-Sites#reviewing-surveys)
- 查看 Ram Tah 任务需要哪些日志，[详见此处](./Ram-Tah-Missions)
- 在设置中，截图转换，[详情见下文](#截图转换)
# 以经纬度坐标对目标定位
使用主窗口上的 `Set target` 来设置目标经纬度坐标:

![image](https://github.com/njthomson/SrvSurvey/assets/3903773/4f33e507-5c4d-42ef-9c39-63e95ea8d865)

当你接近可着陆的天体时，会出现一个叠加层，显示距离和前往目标位置的航向。箭头相对于当前飞船航向指示方向：向上表示正前方，箭头向左则需左转，以此类推。随着你接近目标，箭头会逐渐填充黄色，提示何时进入轨道滑行阶段。

![image](https://github.com/njthomson/SrvSurvey/assets/3903773/bcdbb7e5-bcc5-4528-966f-4dd7240f4459)

# 球形搜索
有时需要或希望访问指定星系附近一定距离内的所有星系。使用主窗口上的按钮 Sphere limit 来设置中心星系和距离:

![image](https://github.com/njthomson/SrvSurvey/assets/3903773/25884008-1345-44c0-aee9-58b7de58f0ff)

一旦激活，覆盖层将出现在 银河地图 的右上角，测量从中心星系到目标星系的距离，如果在距离内则显示绿色，否则显示红色:

![image](https://github.com/njthomson/SrvSurvey/assets/3903773/56e7ee83-d9af-4d16-a57b-86601b5b2787)

# 截图转换:
虽然《精英危险》的其他辅助应用也具备类似功能，但 SrvSurvey 通过以下方式为守护者地点优化了流程:
- 将遗址编号、经纬度、朝向等详细信息印在图像的角落。例如:

  ![image](https://github.com/njthomson/SrvSurvey/assets/3903773/7c6c980f-2ed1-48ae-a243-9fd7e84d0ec8)
- 在文件名中包含遗迹编号。
- 使用空中辅助：在您升至合适高度时，显示指南以保持您的飞船与遗迹原点对齐。这使得从一致的位置拍摄整个遗址的截图变得容易，精确到米以内。一旦达到目标高度，视觉指南将出现，帮助将外部摄像头视图精确对准相关遗址。
![image](https://github.com/njthomson/SrvSurvey/assets/3903773/26cc2a80-c8ab-452b-bccf-168935e68dca)
- 将按类型对齐的航拍截图复制到各自的文件夹中。因此，您将拥有一个仅包含 Alpha 地点图像的文件夹 `Aerial Alpha` ，以及分别用于 Beta、Gamma 等的其他文件夹。
![image](https://github.com/njthomson/SrvSurvey/assets/3903773/6662b415-54b3-47e9-8b85-5da08e6ed96b)
- 由于 Alpha 地点不如其他地点方正，因此提供了旋转它们的选项。这利用了显示器通常横向而非纵向对齐的特点，从而生成更高质量的图像，随后将其旋转为纵向显示:
![image](https://github.com/njthomson/SrvSurvey/assets/3903773/2cad70af-b0d4-4b08-9352-5c46baeab051)
# 消息命令
SrvSurvey 的某些方面可以通过在游戏中发送本地消息来控制，其中一些功能只能通过此类命令实现。以下是所有命令的完整列表及其使用时机:
### 在任何行星或月球上均有效:
`.target here` 使用您当前位置的经纬度作为目标位置。目标经纬度引导覆盖层将显示。更多信息请[参见上文](#以经纬度坐标对目标定位).

`.target off` 隐藏目标经纬度引导叠加层

`.target on` 显示目标经纬度引导叠加层
### 在守护者遗迹有效
`.note <stuff>` 在此地点的笔记中追加“stuff”。笔记可在所有遗迹的表格中查看，并在地图查看器中编辑。.

`z <number>` 将地图缩放级别更改为指定数字，无需加前缀。有效范围为“0.2”到“4.0”。最佳值为缩小：“0.5”，放大：“2”，中等缩放：“1”

`.site [ alpha | beta | gamma ]` 将当前地点类型设置为指定类型。

`.heading` **要么**：使用瞄准网格调用地点航向模式。**如果已经处于地点航向模式**：将当前航向设置为地点航向。

`.heading <number>` 使用指定的数字设置地点航向。

`.tower` 使用您当前的航向设置遗迹塔的朝向。

`.tower <number>` 使用指定的数字设置遗迹塔的朝向。

`.empty` 将当前选中的物品位置记录为空水坑。

`.aerial` 启动空中辅助模式，用于对整个场地进行空中截图。

`.map` 使用空中辅助后恢复地图模式。

`.aim` 根据以下状态显示瞄准辅助叠加层
- 遗迹塔方向 - 如果是步行模式
- 对阿尔法、贝塔或伽玛地点的空中支援——需达到目标高度才能被看见
- 在 SRV 中时不显示瞄准辅助。
### 随时有效
`.kill` 立即关闭 SrvSurvey。
## 即将推出
### 当生物扫描时
`+<name>` 为当前位置添加一个命名的追踪器，每个名称最多可添加 4 个位置。位置按距离排序，最近的排在左边。
> 名称可以是任何单个单词。如果该单词是某个属名的前三个字母，则将使用完整的属名。例如： `+tus` 将为 `Tussock` 添加一个追踪器， `+bac` 为 `Bacterium` 。这也适用于以下命令。
`-<name>` 移除具有该名称的最近跟踪位置。

`=<name>` 移除具有该名称的最远追踪位置。

`--<name>` 移除所有以该名称追踪的位置。

`---` 从所有群组中移除所有已追踪的位置。这在离开或到达星球时进行清理非常有用。
### 景观信号测量
帮助参与 Canonn 景观信号探险 (https://canonn.science/codex/landscape-expedition/) 的指令：

`.submit <extra notes>` 打开 Canonn 景观信号调查表 (https://canonn.fyi/landscape_report) ，根据您已进行 FSS 或 DSS 扫描的行星数量预填信息。

`.nextSystem` 如果您已通过 (https://canonn.fyi/landscape_reservations) 预留了一组星系进行勘测，此操作将检索为您的指挥官预留的下一个星系。它将在左下角显示星系名称并将其复制到剪贴板。