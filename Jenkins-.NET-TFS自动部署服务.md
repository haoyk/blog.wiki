前言
最近受累于测试环境每次发布都很麻烦，因此专门抽时间做了Jenkins的配置和研究。为备忘操作同时为后续小伙们提供指引，特分享此文希望对你有所帮助。

什么是Jenkins
Jenkins是一个开源软件项目，是基于Java开发的一种持续集成工具，用于监控持续重复的工作，旨在提供一个开放易用的软件平台，使软件的持续集成变成可能。 
虽说Jenkins是Java开发的，但它可集成其它开发语言的工程。

Jenkins服务器搭建
我的操作系统是Windows, 确保需要的.NET Framework已经安装。 从Jenkins官网下载Windows的最新版本，一路按提示安装即可，Jenkins将宿主在Windows服务中。

我集成的是.NET+TFS项目，Jenkins有强大的插件库可以支持我们。这些插件需要我们手动安装：

Team Foundation Server Plug-in
VS Team Services Continuous Deployment
MSBuild Plugin
TFS插件配置：

打开Jenkins/系统管理/系统配置，在TFS/Team Services节点配置待集成的TFS Collection。 
需要注意的是，这里需要添加一个TFS用户用于获取代码，该用户一定要新创建，不能使用已存在的用户否则会产生工作区冲突。 

MSBuild插件配置：

由于Jenkins接管了代码的编译动作，所以需要为Jenkins配置编译环境，.Net的编译就是由MSBuild.exe完成的（VS也是调用该程序）。

这里我只提到了MSBuild，但在实际编译过程中它还依赖了VS的其它环境参数及配置文件，鉴于我踩过的坑这里强烈建议在Jenkins服务器上安装与开发环境相同版本的VS，以保证编译环境一致。

打开Jenkins/系统管理/Global Tool Configuration页面，完成MSBuild配置： 

配置持续集成Job
1、新建Job
打开Jenkins管理页面，我这里是http://192.168.2.17:9090/ ,在Dashboard页面点击新建，输入任务名称并选择构建一个自由风格的软件项目，点击OK按钮。 1

2、General
在General选项卡中点击高级修改工作空间目录，其它保持默认即可。 2 如图，我指定了我的工作空间是E:\Builds\Jenkins\Source\仿真,这个路径是Jenkins服务器的路径。源代码都会被获取到这里，之后的工作都在一个根目录下进行。

3、源码管理
选择Team Foundation Version Control，该选项不是原生支持的需要安装插件。 3 填入TFS的Collection URL和Project path，注意Project path是要从TFS获取代码的根目录，它需要以$/开头。

在Credentials填入TFS用户，这里一定要新建一个用于Jenkins获取代码的用户，切记，切记~

4、构建
构建触发器和构建环境可按需求自己勾选，我这里都保持默认。

构建一步是Build操作的核心环节，在这一步依照我们项目需求完成以下操作：

还原Nuget包
编译并发布工程
备份IIS运行时工程
部署新代码至IIS运行时工程
#4.1还原Nuget包
由于项目中使用Nuget来引用外部Dll而这些Dll是不会上传至TFS服务器上的，这就需要在Build的时候还原Nuget包。

使用VS开发的时候我们只需要右键解决方案选择还原Nuget包就可以了，但Jenkins没有VS的支持就需要我们通过命令行手动还原了。

首先，下载Nuget包管理工具Nuget.exe，将其拷贝至Jenkin服务器。

之后增加构建步骤->Execute Windows batch command 4 输入命令:

E:\ss\Tools\nuget.exe restore .\WebSite-仿真\Solutions\MeiLian.BusinessSystem.sln  
其中 
E:\ss\Tools是Nuget.exe在Jenkin服务器上的存放路径; 
restore是Nuget的命令参数，表示还原Nuget包; 
.\WebSite-仿真\Solutions\MeiLian.BusinessSystem.sln是相对Project path的解决方案路径。

5、编译并发布工程
因为我们项目是.Net运行时环境它需要MSBuild插件的支持，在安装完MSBuild插件并配置完成之后点击 
增加构建步骤->Build a Visual Studio project or solution using MSBuild 5 MSBuild Version选择之前配置的MSBuild，Build File填入解决方案相对路径。 
Arguments中填写

/t:Rebuild
/p:Configuration=FangZhen
/p:VisualStudioVersion=15.0
/p:DeployOnBuild=true;PublishProfile=FangZhen
Rebuild表示重新编码 
Configuration即活动解决方案配置，FangZhen是我自己创建的，默认是Debug和Release。  VisualStudioVersion表示VS的版本号VS2017对应15.0，这里与开发环境的VS版本一致。 
PublishProfile指定了发布配置文件名称，FangZhen是我创建的配置文件名称，记着要签入TFS。 11

6、备份及部署新代码
部署线上环境分为两步：备份代码，覆盖代码。 执行事先写好的批处理文件： 11

备份没会可说的，覆盖新代码的核心代码如下：

XCOPY SourcePath TargetPath /Y /D /R /S  
这里使用了XCOPY命令： 
/Y 取消提示以确认要覆盖现有目标文件。 
/D 只复制那些源时间比目标时间新的文件。 
/R 覆盖只读文件。 
/S 复制目录和子目录，不包括空目录。

执行Job及监控
Job创建成功后就可以点击Dashboard右侧按钮执行Build了。 
 如图S列蓝色状态灯表示执行成功，红色表示失败。 
W列表示近期Build健康度，全部成功则显示小太阳图标。 
点击Job名称可查看Job及每次Build详情。其中变更记录是我们常关心的，它里面记录了每次Build所涉及的变更集。 
13

The End.

