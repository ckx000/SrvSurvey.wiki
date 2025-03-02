SrvSurvey 通过显示遗址上可用的日志以及扫描相关方尖碑所需的物品，协助完成 拉姆-塔赫 [Ram Tah] 任务:

![image](https://github.com/njthomson/SrvSurvey/assets/3903773/ca75140f-a22b-4fd7-9e8d-bac603cd4e4b)


## 跟踪进度

SrvSurvey 还设有一个窗口，用于跟踪您每项任务的进度。点击主窗口上的"Ram Tah Mission"按钮即可打开此窗口。

![image](https://github.com/njthomson/SrvSurvey/assets/3903773/f77cc742-2265-4f0c-8223-56bd2c716f2a)

扫描方尖碑时，复选框将自动更新，当您距离活动方尖碑约 25 米内时，会出现虚线边框。在某些地点，方尖碑可能彼此靠近，您可能需要调整 SRV 的位置以触发正确的方尖碑，或者您可以手动勾选复选框。您可以通过下方显示的覆盖图来判断 SrvSurvey 认为哪个方尖碑最近。

>注意：SrvSurvey 使用 `MaterialCollected` 日志条目，但对于已填满守护者数据材料配额的指挥官，这些条目将不会出现，游戏中会通过"Unable to receive data! Storage full"的消息明确提示。如果发生这种情况：点击 `Toggle obelisk` 按钮或发送游戏内消息 `.os` （针对方尖碑扫描）将触发与 SrvSurvey 自动检测扫描时相同的行为。
 
![image](https://github.com/njthomson/SrvSurvey/assets/3903773/a43f6b3b-ebc0-4b87-8c22-ceb0bc6f8888)



## 地点覆盖层

在守护者遗址进行拉姆-塔赫[Ram Tah]任务时，有 3 个覆盖层可提供帮助:

顶部中间的覆盖层显示了 SrvSurvey 认为您最接近的方尖碑，以及所需的物品和扫描后将接收到的日志信息。为了帮助找到这些物品，点的颜色与左侧地图上的点相匹配。如果物品当前不在您的货物中，它们将显示为红色:

![image](https://github.com/njthomson/SrvSurvey/assets/3903773/ddc7001e-3a08-4e60-9f0a-861fbc5998b2)


左手边的地图叠加层显示了哪些方尖碑是激活的，当你接近任何方尖碑约 30 米内时，地图会自动放大。激活的方尖碑在地图上投射出"光芒"，以指示它们面向的方向。光芒的颜色含义如下:
 - 橙色：方尖碑之前已扫描。
 - 白色：方尖碑尚未被扫描，但你已经获取了它提供的日志——只有在拉姆-塔赫[Ram Tah]任务激活时才会如此。
 - 蓝色：方尖碑尚未被扫描。当任一拉姆-塔赫[Ram Tah]任务处于激活状态时，方尖碑会提供你尚未获取的日志。

![image](https://github.com/njthomson/SrvSurvey/assets/3903773/9bd49734-fc11-4fd4-b858-15fc9284a151)

当任一拉姆-塔赫[Ram Tah]任务激活时，界面右侧将出现一个新的中间覆盖层，显示该地点所需的所有日志、所需物品（若不在你的货物中则以红色显示），以及哪块方尖碑能提供这些信息。当你靠近方尖碑约 25 米范围内时，这些信息会以蓝色高亮显示。

在第 3 行我们可以看到，日志 Culture #20 可以从方尖碑 M02 或 R25 扫描，但我们需要先找到一个遗物

![image](https://github.com/njthomson/SrvSurvey/assets/3903773/4d4e0f36-e728-44f3-9431-bf7e68869ff2)


此叠加层在查看右侧内部 HUD 时保持可见，便于您在 SRV 和飞船之间轻松识别需要转移的物品。

有些地点有许多方尖碑，找到通往每一座的路并不总是容易的。SrvSurvey 可以显示一条线及到任何活跃方尖碑的距离。只需在游戏中发送消息 `.to G04` 以锁定 G 组中的 20 号方尖碑。发送仅 `.to` 即可清除当前目标。

![image](https://github.com/njthomson/SrvSurvey/assets/3903773/21cc6fab-9ffe-4c4c-9a95-6879202571b6)


## 星系覆盖层

当前星系中所有守护者遗址的简要概览显示在第四层叠加界面上。此界面在超级巡航、查看星系地图或观察左侧外部 HUD 时出现。当任一拉姆-塔赫[Ram Tah]任务激活时，额外一行将显示每个遗址可获取的所需日志。

![image](https://github.com/njthomson/SrvSurvey/assets/3903773/5a13ed2f-4911-456b-b417-f6143556b2b1)


# 搜索遗址

最后……你如何选择下一个要访问的星系以获取所需的日志？使用 SrvSurvey 主窗口中的"All Guardian Sites"按钮查看所有守护者遗址的表格。（最近更新为显示遗迹、结构和信标合并后的信息）。

使用复选框"Show Ram Tah Logs"查看每个遗址可用的日志。与覆盖层不同，这不会根据您已收集的内容进行过滤。使用筛选框搜索包含所需日志的站点。例如：要查找包含第一次拉姆-塔赫[Ram Tah]任务的 Biology #2 的遗址，使用"B2"进行筛选。对于第二次任务，使用"#20"筛选以查看包含Log #20 的遗址。

![image](https://github.com/njthomson/SrvSurvey/assets/3903773/30bc069b-7990-4676-b48b-af07936a8182)


