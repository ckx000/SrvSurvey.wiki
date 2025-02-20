# 基本POI

自版本 `1.1.0.26` 起，可以向地图添加 SrvSurvey 之前未知的新 POI。这些 POI 将本地存储，并需要通过表格窗口中的 `Share your discovered data` 按钮提交

要添加新的兴趣点（POI），只需穿着套装站在其上方并发送游戏内消息 `.add <thing>` ，其中 *thing* 可以是以下任一术语。如果操作失误，只需发送 `.remove` 。这些新的 POI 将被命名为 `x1` 、 `x2` 等，并自动显示为 _"存在"_。无法将它们标记为不存在或空置，若不再活跃存在则应予以移除。您可以像测量现有遗迹塔一样测量新遗迹塔的朝向。


- casket
- orb
- relic
- tablet
- totem
- urn

对于基本物品，尽量站在物品上，或尽可能靠近发光区域的中心。对于遗迹塔——你需要直接站在发光的蓝色遗迹上，这样你会随着它上下浮动：

![image](https://github.com/njthomson/SrvSurvey/assets/3903773/9d8af998-8e48-4fe0-844e-db5d307b7fe3)

某些物品有从起始位置滚出的倾向——你仍应站在发光区域，即物品开始的位置，而非它们最终停留的地方

![image](https://github.com/njthomson/SrvSurvey/assets/3903773/1ce4e7f5-39e2-4ff7-8cc2-284daba9ca86)
# 方向性 POI
光能塔(Pylon) 和 Component Towers 要求你在输入 `.add pylon` 或 `.add component` 之前面向特定方向。为了获得最佳效果，在 **发送消息前** 立即切换武器或工具——这会使游戏更新 SrvSurvey 读取的位置和朝向。
## 添加 光能塔(Pylons)
添加塔楼时，务必朝向与射击灯光激活所需相同的方向:

![image](https://github.com/njthomson/SrvSurvey/assets/3903773/7992a76b-d0bc-4654-8d29-114c3b2e1154)
![image](https://github.com/njthomson/SrvSurvey/assets/3903773/7ab64be7-3043-4fac-acce-3d248f62ace0)
## 添加 组件塔(Component Towers)
添加组件塔(Component Towers)时，您应站在第二高的部分，面向最高处，使前方的边缘与您的脚垂直:

![image](https://github.com/njthomson/SrvSurvey/assets/3903773/71606fbb-7ab7-4630-80e2-674697ae0c26)