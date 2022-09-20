### 增强型节点图窗口，增加了一些原版没有的功能
# 安装方法（2选1）
## 1. 修改源文件
1）修改工程`Assets`文件夹中的`HFF-Code-CSharp.dll`文件，删除其中的`NodeGraphEditor`类，保存<br>
2）导入`NodeGraphEditor.cs`和`NodeWindowEx.cs`放入工程中`Editor`文件夹（没有请自行创建）,`NodeWindowSettings.cs`放入`非Editor`文件夹<br>
使用时点击`Node Graph`脚本上的`Show Graph Ex`即可打开<br>
![](https://raw.githubusercontent.com/wiki/shiroyoumu/ShiroFC/img/ex7.png)
## 2. 不修改源文件
1）导入`NodeGraphEx.cs`和`NodeWindowSettings.cs`至任意`非Editor`文件夹<br>
2）导入`NodeGraphExEditor.cs`和`NodeWindowEx.cs`文件放入工程中`Editor`文件夹（没有请自行创建）<br>
使用时请保证`Node Graph`同物体上挂载`Node Graph Ex`脚本，点击`Node Graph Ex`脚本上的`Show Graph Ex`即可打开<br>
![](https://raw.githubusercontent.com/wiki/shiroyoumu/ShiroFC/img/ex6.png)<br><br>
**注意：增强型节点图窗口与原版节点图窗口不可同时打开使用**

# 主界面
![](https://raw.githubusercontent.com/wiki/shiroyoumu/ShiroFC/img/ex1.png)
## 1. 实时更新按钮
同原版`Live Update`复选框，开启后（绿色视为开启）信号值等将会实时更新
## 2. 跟踪选中节点按钮
同原版`Track Selection`复选框，开启后（绿色视为开启）在`Hierarchy`面板中选中物体，其所属节点图将会显示
## 3. 刷新按钮
同原版`Refresh`按钮，可添加快捷键
## 4. 向上一级按钮
同原版`▲ Up`按钮，显示外层一级节点图
## 5. 添加注释按钮
同原版`Add Comment`按钮，在该节点图上添加一个注释节点
## 6. 对齐网格按钮
同原版`Snap to grid`按钮，将当前图中所有节点位置对齐至网格格点
## 7. 小地图切换按钮
开启时（绿色视为开启）显示右下角小地图
## 8. 打开配置窗口按钮
打开节点图配置窗口，见[节点图配置窗口](https://github.com/shiroyoumu/ShiroFC/wiki/6.-Node-Window-Ex#%E9%85%8D%E7%BD%AE%E7%AA%97%E5%8F%A3)
## 9. 信息栏
显示当前鼠标位置以及连接端口时的端口信息
## 10. 小地图区域
显示当前节点图中各节点的分布情况。<br>
整个小地图区域（浅灰色）为当前节点图的范围，深灰色为当前视角所在位置，各节点将根据大小比例、节点颜色进行绘制

# 配置窗口
节点图中所有的配置选项，可在左侧看到预览效果<br>
![](https://raw.githubusercontent.com/wiki/shiroyoumu/ShiroFC/img/ex3.png)<br>
## 节点图宽度、高度
调整节点图总大小
## 节点图背景网格宽度、高度
调整背景网格大小
## 节点图网格背景色
调整背景网格背景色
## 节点图网格颜色
调整背景网格颜色
## 节点连接线颜色
调整连好的连接线颜色
## 正在连接的连接线颜色
调整正在连接的连接线颜色
## 开启连线提示
## 提示连线颜色
调整提示连线颜色
## 节点图节点颜色
调整带有输入输出接口的`NodeGraph`节点的颜色
## 节点图I/O节点颜色
调整`NodeGraph`内部输入输出接口颜色
## 节点图注释节点颜色
调整注释节点颜色
## 节点图高亮框颜色
调整节点图高亮框颜色
## 节点图接口颜色范围、节点图接口颜色
根据接口的信号值调整接口（小白圈）颜色<br>
![](https://raw.githubusercontent.com/wiki/shiroyoumu/ShiroFC/img/ex5.png)<br>
当接口信号值小于左侧值时，接口颜色为最左侧的颜色<br>
当接口信号值介于左右值之间时，接口颜色将从左至右均匀变化<br>
当接口信号值大于右侧值时，接口颜色为最右侧的颜色<br>
## 刷新节点图快捷键
## 对齐网格快捷键
## 节点属性窗口是否失焦关闭
开启失焦关闭将导致节点颜色在属性窗口中无法修改，但其仍可以在`Inspector`面板中修改
## 添加节点至：
右键添加非`Net Signal`节点时，节点的添加位置<br>
节点图：添加至当前节点图物体上<br>
选中的物体：添加至当前`Hierarchy`中选中的物体上
## 添加Net Signal至：
右键添加`Net Signal`节点时，节点的添加位置<br>
节点图：添加至当前节点图物体上<br>
选中的物体：添加至当前`Hierarchy`中选中的物体上
## 快速添加NetSignal快捷键
按住对应快捷键然后在节点图空白处点击`鼠标左键`即可添加对应脚本
## 快速添加UnityEvent快捷键
按住对应快捷键然后在节点图空白处点击`鼠标左键`即可添加对应脚本
## 快速添加SignalCombine快捷键
按住对应快捷键然后在节点图空白处点击`鼠标左键`即可添加对应脚本
## 快速添加SignalTime快捷键
按住对应快捷键然后在节点图空白处点击`鼠标左键`即可添加对应脚本
## 快速添加MathInRange快捷键
按住对应快捷键然后在节点图空白处点击`鼠标左键`即可添加对应脚本
## 快速添加TriggerVolume快捷键
按住对应快捷键然后在节点图空白处点击`鼠标左键`即可添加对应脚本

# 节点属性窗口
在节点上按下`鼠标右键`即可打开<br>
![](https://raw.githubusercontent.com/wiki/shiroyoumu/ShiroFC/img/ex2.png)<br>
可以在上面修改节点的数值、删除节点、复制节点。支持同种类型节点多选编辑。
## 窗口模式
即勾选`节点属性窗口是否失焦关闭`。该模式下如窗口失去焦点将会自动关闭，这也导致该模式下无法修改如颜色、资源引用等需要打开子窗口的操作。
## 面板模式
即不勾选`节点属性窗口是否失焦关闭`。该模式下可通过`鼠标右键`点击任意节点打开面板，窗口失去焦点也不会关闭，类似于原版节点图的属性区域。

# 其他功能
## 节点接口连接提示
进行连线时，鼠标靠近可连接的接口时会显示提示线，此时，如果松开左键，该连接线将会自动连接到该提示接口上。
## 高亮连接线
与选中节点相连的连接线会高亮显示。
## 框选
在节点图空白处按住`鼠标左键`即可进行框选，选中的节点会带有高亮框。
## 多节点移动
拖动任意选中物体，可使所有选中物体同时移动。
## 删除节点
按下`Del`键将删除所有选中的节点。
## 右键菜单
![](https://raw.githubusercontent.com/wiki/shiroyoumu/ShiroFC/img/ex4.png)<br>
在节点图空白处按下`鼠标右键`即可打开菜单。
## 断开连线
在节点的输入端接口上原地点击`鼠标左键`即可断开该输入端的连接
## 注释节点
节点图注释现在可以直接在图中输入中文。









