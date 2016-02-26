Studio 开发入门
1. 基础知识
1) 版本控制
1.Git入门

廖雪峰 《Git教程》

Github在线入门教程（英文）

2.Github与Git@OSC

Github与Git@OSC都是免费的Git托管网站。前者为全世界最大的开源代码托管网站，但有被墙的风险，且只能免费创建一个私有项目；后者是国内的Git托管网站，支持无限个私有项目托管。

3.配置本地Git环境

参见OSChina官方教程

4.代码获取

CDTStudio目前尚未正式开源，若要获取代码，请联系管理员@陈关州。

代码Git地址：git@git.oschina.net:cgz/CDTStudio.git

2) CMake
CMake是一个跨平台的代码构建系统。去官网找文档可以了解如何编译项目。

2.编译环境搭建
1) Windows
1.OSGeo4W

OSGeo4W是一个提供Windows系统上的空间开源代码的二进制库的项目。下载好安装程序，双击setup选择“Advanced install”，然后单击“下一步”。 输入图片说明 下载安装QGIS、GDAL、OpenCV和QT4.8.5。

2.STxxL

STxxL是一个用于处理大于内存数据的库，由CMake构建（官方文档）。在构建CDTStudio之前，需要编译此库。

由于STxxL限制，用VS2010编译时，需要与Boost库一起编译，这里是STxxL编译教程。

3.QWT6.0

QWT是一个基于Qt的图表控件库。

4.配置环境变量

新建环境变量，其中变量名分别为：

OSGEO4W_ROOT
BOOST_LIBRARYDIR
BOOST_ROOT
QGIS_ROOT
QWT_ROOT
STXXL_ROOT
变量值分别是第三方库的lib文件夹所在文件夹的目录地址，例如OSGEO4W_ROOT对应C:\OSGeo4W64。

新建环境变量QT_PLUGIN_PATH，变量值是QT库中的plugins文件夹的目录地址（例如：C:\OSGeo4W64\apps\Qt4\plugins）。

此外，还需新建环境变量PATH，变量值是各个第三方库的bin文件夹的目录地址（例如：C:\OSGeo4W64\bin;C:\OSGeo4W64\apps\qgis\bin;C:\qwt6\bin;C:\boost_1_55_0\lib64-msvc-10.0;）。

5.安装Qt Creator

（下载地址），使用Release模式编译项目。（本项目暂不支持Debug模式）

6.复制QGIS插件

将QGIS库中的插件文件夹（例如：C:\OSGeo4W64\apps\qgis\plugins）复制到CDTStudio编译好的bin目录下，选择合并文件夹。

7.运行程序。

3.编译自己的插件
Qt plugin提供了强大的插件功能,以下为快速示例步骤：

plugin接口实现

1 新建一个类（PlugInterface），里面有一组纯虚的接口函数（只有纯虚函数）。
2 在这个类后加上Q_DECLARE_INTERFACE宏。宏的第一个参数为PlugInterface类名，第二个参数是版本描述以及说明。
plugin类实现

1 声明一个plugin的类（PluginInstance），它继承QObject和主程序的接口类PlugInterface。
2 在该类中使用Q_OBJECT和Q_INTERFACES宏；Q_INTERFACES的参数为PlugInterface。
3 在PluginInstance实现结束后（PluginInstance.cpp最后）用Q_EXPORT_PLUGIN2导出；Q_EXPORT_PLUGIN2的第一个参数是输出的dll的名字，第二个参数为plugin类名PluginInstance。
主程序调用

1 在主程序中需要的地方用QPluginLoader加载plugins；
2 执行plugin里的函数。
4.常见问题
C:\Program Files (x86)\Microsoft Visual Studio 10.0\VC\include\stdint.h:17: error: C2371: “int8_t”: 重定义；不同的基类型
把C:\osgeo4w64\include\spatialindex\tools\Tools.h文件中的

typedef __int8 int8_t;
注释掉，然后rebuild就行。