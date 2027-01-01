![语言](https://img.shields.io/badge/语言-verilog_(IEEE1364_2001)-9A90FD.svg) ![部署](https://img.shields.io/badge/部署-vivado-FF1010.svg)

| [中文](#cn)  |  [English](#en)

<span id="cn">FPGA解码4line MIPI视频 IMX291/IMX290摄像头采集 提供工程源码和技术支持</span>
===========================

# 1、前言

FPGA图像采集领域目前协议最复杂、技术难度最高的应该就是MIPI协议了，MIPI解码难度之高，令无数英雄竞折腰，以至于Xilinx官方不得不推出专用的IP核供开发者使用，不然太高端的操作直接吓退一大批FPGA开发者，就没人玩儿了。

本设计基于Xilinx的Kintex7开发板，采集IMX291/IMX290摄像头的 1080P 4Line MIPI视频，摄像头引脚接Kintex7的 BANK16 LVDS_25 差分引脚，经过纯vhdl实现的 CSI2 RX模块输出Bayer视频，再经过Bayer转RGB模块输出RGB视频，再经过图像增强模块增强图像质量，这里主要用到了白平衡，然后将图像送入DDR3中做三帧缓存后读出，再生成标准的VGA时序和HDMI输出模块，最后输出HDMI显示器；

本文详细描述了设计方案，工程代码编译通过后上板调试验证，可直接项目移植，适用于在校学生做毕业设计、研究生项目开发，也适用于在职工程师做项目开发，可应用于医疗、军工等行业的数字成像和图像传输领域；

提供完整的、跑通的工程源码和技术支持；

工程源码和技术支持的获取方式放在了文章末尾，请耐心看到最后；

关于MIPI协议，请自行搜索，csdn就有很多大佬讲得很详细，我就不多写这块了；

# 2、Xilinx官方主推的MIPI解码方案

Xilinx官方主推的MIPI解码方案是专用IP核，在vivado的ip仓库里输入MIPI就会看到如下的一堆IP： Xilinx方案使用很简单，调用IP就行，用SDK配置即可使用，MIPI解码后的数据格式为AXIS，方便与他家的VDMA之类的IP对接，你无须关心复杂的MIPI协议即可畅玩儿MIPI，但问题就来了，如果你用的FPGA不是Xilinx家的怎么办？ 关于Xilinx自家的MIPI方案，请参考我之前写的文章；

Xilinx的MIPI方案

![](https://i-blog.csdnimg.cn/blog_migrate/162f36af55d5f3996b497f9390a4722c.png)

# 3、我已有的MIPI解码方案

我这里目前已有丰富的基于FPGA的MIPI编解码方案，主要是MIPI解码的，既有纯vhdl实现的MIPI解码，也有调用Xilinx官方IP实现的MIPI解码，既有2line的MIPI解码，也有4line的MIPI解码，既有4K分辨率的MIPI解码，也有小到720P分辨率的MIPI解码，既有基于Xilinx平台FPGA的MIPI解码也有基于Altera平台FPGA的MIPI解码，还有基于Lattice平台FPGA的MIPI解码，后续还将继续推出更过国产FPGA的MIPI解码方案，毕竟目前国产化方案才是未来主流，后续也将推出更多MIPI编码的DSI方案，努力将FPGA的MIPI编解码方案做成白菜价。

基于此，我专门建了一个MIPI编解码的专栏，并将MIPI编解码的博客都放到了专栏里整理，对FPGA编解码MIPI有项目需求或学习兴趣的兄弟可以去我的专栏看看，专栏地址如下： 点击直接前往专栏

# 4、本 MIPI CSI2 模块性能及其优越性

本方案MIPI解码后的视频时序为VGA时序，即行同步，场同步，数据有效，数据信号；

方便后端直接处理；

解串部分使用Xilinx源语，本工程用到的是7系列源语，更高级别的FPGA应用，需要更改源语参数，但问题不大；

一个字：牛逼，表现如下： 1：纯Vhdl代码实现，学习性和阅读性达到天花板；

2：移植性还可以，只要兼容Xilinx解串源语的FPGA均可移植；

3：算法达到天花板，标准的CSI2接收协议实现解码；

4：实用性达到天花板，采用OV4689摄像头作为输入，不同于市面上验证性和实验性的工程，本设计直接面向实用工程，贴近真实项目，MIPI输入，2路视频输出，做类似项目的兄弟可直接拿去用，一个月工资直接拿到手。

5：支持高达4K分辨率的MIPI视频解码；

6：时序收敛很到位，考虑到MIPI协议的复杂性和时序的高要求，所以没有采用时序收敛不强的verilog，而是VHDL，虽然阅读性可能会低一些，但用户只需要知道用户接口即可，并不需要去看内部的复杂代码；

7：自定义IP封装，方便Xilinx系列FPGA用户调用和使用；

# 5、vivado工程介绍

工程设计架构如下： 开发板FPGA型号：Xilinx Kintex7 xc7k325tffg900-2；

开发环境：vivado2020.2；

输入：IMX291/IMX290；

4line；

分辨率1920x1080；

输出：HDMI；

分辨率1920x1080；

工程Block Design如下： 4line MIPI解码模块详解，点击这个+号可展开IP；

![](https://i-blog.csdnimg.cn/blog_migrate/5e2abe146701ab97a291446ae49d8849.png)

![](https://i-blog.csdnimg.cn/blog_migrate/9b078ed3435ee43b7cfa913a3f6e2fc8.png)

展开后的4line MIPI解码模块如下： 4line MIPI解码模块配置界面如下： bayer转RGB不需要配置；

白平衡图像增强模块配置界面如下： 展开后的图像缓存与缩放解码模块如下： 写控制器模块配置界面如下： 读控制器模块配置界面如下： 工程代码架构如下： 逻辑资源消耗和功耗如下：

![](https://i-blog.csdnimg.cn/blog_migrate/548533d48c609aa1a53af8e651b15450.png)

![](https://i-blog.csdnimg.cn/blog_migrate/713d2d9f9a4867091a088b6704ff1921.png)

![](https://i-blog.csdnimg.cn/blog_migrate/80fb031dcf4ba262be1e453e57cc43eb.png)

![](https://i-blog.csdnimg.cn/blog_migrate/a46e54b35d32ce1ad204923fb9e875b4.png)

![](https://i-blog.csdnimg.cn/blog_migrate/f9073262e158963462471746d9b73cb5.png)

![](https://i-blog.csdnimg.cn/blog_migrate/7f6582ac7494d5bd6ac56e872bf0e64c.png)

![](https://i-blog.csdnimg.cn/blog_migrate/5c1194b1ab142a8a6604064a9d30c46a.png)

![](https://i-blog.csdnimg.cn/blog_migrate/02cf412e4f4dca286e89a2304aa587bd.png)

![](https://i-blog.csdnimg.cn/blog_migrate/a20d3f02ef667ab442130fe63bf2fee7.png)

# 6、工程移植说明

## vivado版本不一致处理

1：如果你的vivado版本与本工程vivado版本一致，则直接打开工程；

2：如果你的vivado版本低于本工程vivado版本，则需要打开工程后，点击文件–>另存为；

但此方法并不保险，最保险的方法是将你的vivado版本升级到本工程vivado的版本或者更高版本；

3：如果你的vivado版本高于本工程vivado版本，解决如下： 打开工程后会发现IP都被锁住了，如下： 此时需要升级IP，操作如下：

![](https://i-blog.csdnimg.cn/blog_migrate/bc48ac9fcff3ccf75afc3b8c93903943.png)

![](https://i-blog.csdnimg.cn/blog_migrate/5339765854d33895fd1ef5f32b7c7316.png)

![](https://i-blog.csdnimg.cn/blog_migrate/2ac63999d842a4c6fb1d7380d6ca5e97.png)

![](https://i-blog.csdnimg.cn/blog_migrate/89ba314f110850af150597ba2bc53bc5.png)

![](https://i-blog.csdnimg.cn/blog_migrate/927dd0bd87ca3d4e31ff5dfd91915c65.png)

## FPGA型号不一致处理

如果你的FPGA型号与我的不一致，则需要更改FPGA型号，操作如下： 更改FPGA型号后还需要升级IP，升级IP的方法前面已经讲述了；

![](https://i-blog.csdnimg.cn/blog_migrate/bfd4a4312f7a07d96dbdf352ca7cdf56.png)

![](https://i-blog.csdnimg.cn/blog_migrate/62e7842d8f47097e251eab0531279f6c.png)

![](https://i-blog.csdnimg.cn/blog_migrate/1a056eeffb8fd0c0e59755520973eb2c.png)

## 其他注意事项

1：由于每个板子的DDR不一定完全一样，所以MIG IP需要根据你自己的原理图进行配置，甚至可以直接删掉我这里原工程的MIG并重新添加IP，重新配置；

2：根据你自己的原理图修改引脚约束，在xdc文件中修改即可；

3：纯FPGA移植到Zynq需要在工程中添加zynq软核；

# 7、上板调试验证

IMX291/IMX290摄像头，这种某宝一百多的便宜货。

使用移植方法说明： 1、本工程vivado版本为2020.2，较低版本打开后即使另存为也可能出现问题，较高版本打开后升级IP，理论上不会出问题，这也是xilinx被AMD收购后出现的vivado软件越做越差的表现，所以建议使用vivado2020.2打开使用本工程；

2、本工程各个功能模块源码与IP一共放在顶层文件，请勿删除 其中任何一个文件，否则编译不通过；

![](https://i-blog.csdnimg.cn/blog_migrate/0cafcc1301870cbe43a2efc87ea4f080.png)

工程运行如下：

![](https://i-blog.csdnimg.cn/blog_migrate/715f35639550fddc80a5f5d9a9d2cb57.png)

![](https://i-blog.csdnimg.cn/blog_migrate/05175ae3ec2b7784dd9b565c04d1fb0d.png)

# 8、福利：工程代码的获取

福利：工程代码的获取 代码太大，无法邮箱发送，以某度网盘链接方式发送， 资料获取方式：私，或者文章末尾的V名片。

网盘资料如下：

![](https://i-blog.csdnimg.cn/blog_migrate/8515bad6342cde86db1763a3240a0dd3.png)

工程代码可直接到阿里巴巴旗下的淘宝购买；

购买链接如下：

[点击前往购买](https://item.taobao.com/item.htm?ft=t&id=711037641178)

# 相关链接
我已有的所有FPGA工程源码总目录----方便你快速找到自己喜欢的项目：

https://blog.csdn.net/qq_41667729/article/details/136248861

我的淘宝（阿里巴巴集团）店铺：

https://shop383361986.taobao.com/category.htm?spm=pc_detail.30350276.shop_block.dshopinfo.23f27dd68UlkDT&topIds=705256298361

<span id="en">Lattice FPGA Decoding of 4-Line MIPI Video, IMX291/IMX290 Camera Acquisition, with Project Source Code and Technical Support</span>
===========================

# 1. Background

In the FPGA image acquisition field, the most complex protocol and one of the highest technical difficulties should be the MIPI protocol. The difficulty of MIPI decoding is so high that countless heroes have been overwhelmed, so Xilinx had to launch a dedicated IP core for developers, otherwise the too-high-end operation would directly scare away a large number of FPGA developers and no one would play anymore.

This design is based on the Xilinx Kintex7 development board, collecting 1080P 4-Line MIPI video from the IMX291/IMX290 camera. The camera pins are connected to the BANK16 LVDS_25 differential pins of the Kintex7; after the CSI2 RX module implemented in pure VHDL, Bayer video is output; then the Bayer to RGB module outputs RGB video; then the image enhancement module enhances the image quality, mainly using white balance; then the image is sent to DDR3 for 3-frame buffering; then the image is read out from DDR3 and sent to the HDMI output module, and finally the image is displayed on the monitor;

This article describes the design scheme in detail. The project code is compiled and verified on board, and can be directly ported to projects. It is suitable for college students to do graduation design and graduate project development, as well as for in-service engineers to do project development, and can be applied to digital imaging and image transmission in medical, military and other industries;

Complete, working project source code and technical support are provided;

The way to obtain the project source code and technical support is placed at the end of the article, please read patiently to the end;

For the MIPI protocol, please search by yourself. There are many experts on CSDN who explain it in detail, so I will not write more about it here;

# 2. The MIPI Decoding Solution Officially Promoted by Xilinx

The MIPI decoding solution officially promoted by Xilinx is a dedicated IP core. Enter MIPI in the vivado IP repository and you will see a bunch of IPs as follows: The Xilinx solution is easy to use, just call the IP and configure it with the SDK. The decoded MIPI data format is AXIS, which is convenient for connecting with IPs such as VDMA. You do not need to care about the complex MIPI protocol to play with MIPI, but here comes the problem: what if the FPGA you use is not from Xilinx?

About Xilinx MIPI solution...

The Xilinx MIPI solution:

![](https://i-blog.csdnimg.cn/blog_migrate/162f36af55d5f3996b497f9390a4722c.png)

# 3. MIPI Decoding Solutions I Already Have

I currently have rich FPGA-based MIPI encode/decode solutions, mainly MIPI decoding, including both pure VHDL MIPI decoding and MIPI decoding using Xilinx official IPs, both 2-lane MIPI decoding and 4-lane MIPI decoding, both 4K resolution MIPI decoding and lower 720P resolution MIPI decoding, both Xilinx platform FPGA MIPI decoding and Altera platform FPGA MIPI decoding;

So I built a dedicated MIPI encode/decode column and put all MIPI encode/decode blogs into it. Friends who have project needs or learning interest in FPGA MIPI encode/decode can visit my column. The column address is as follows: Click to go to the column

# 4. Performance and Advantages of This MIPI CSI2 Module

The video timing after MIPI decoding in this scheme is VGA timing, that is, line sync, field sync, data valid, and data signal;

Convenient for direct processing at the back end;

The deserialization part uses Xilinx primitives. This project uses 7-series primitives. For higher-level FPGA applications, the primitive parameters need to be changed, but this is not a big problem;

One word: awesome, as follows: 1: Implemented in pure VHDL code, with the highest level of learnability and readability;

2: Good portability, as long as the FPGA is compatible with Xilinx deserialization primitives, it can be ported;

3: The algorithm reaches the highest level, implementing decoding with the standard CSI2 receive protocol;

4: The practicality reaches the highest level. The OV4689 camera is used as input. Unlike verification and experimental projects on the market, this design is directly oriented to practical engineering and close to real projects. MIPI input, 2-channel video output. Friends doing similar projects can use it directly, and one month's salary is directly in hand.

5: Supports MIPI video decoding up to 4K resolution;

6: Timing closure is in place. Considering the complexity of the MIPI protocol and the high timing requirements, Verilog with poor timing closure is not used, but VHDL. Although readability may be lower, users only need to know the user interface and do not need to read the complex internal code;

7: Custom IP packaging, convenient for Xilinx series FPGA users to call and use;

# 5. Vivado Project Introduction

The project design architecture is as follows: Development board FPGA model: Xilinx Kintex7 xc7k325tffg900-2;

Development environment: vivado2020.2;

Input: IMX291/IMX290;

4line;

Resolution 1920x1080;

Output: HDMI;

Resolution 1920x1080;

The project Block Design is as follows: For details of the 4-line MIPI decoding module, click this + sign to expand the IP;

![Design block diagram](./figures/fig02_block_diagram_EN.png)

![](https://i-blog.csdnimg.cn/blog_migrate/9b078ed3435ee43b7cfa913a3f6e2fc8.png)

The expanded 4-line MIPI decoding module is as follows: The configuration interface of the 4-line MIPI decoding module is as follows: Bayer to RGB does not need configuration;

The configuration interface of the white balance image enhancement module is as follows: The expanded image buffering and scaling decoding module is as follows: The write controller module configuration interface is as follows: The read controller module configuration interface is as follows: The project code architecture is as follows: The logic resource consumption and power consumption are as follows:

![](https://i-blog.csdnimg.cn/blog_migrate/548533d48c609aa1a53af8e651b15450.png)

![](https://i-blog.csdnimg.cn/blog_migrate/713d2d9f9a4867091a088b6704ff1921.png)

![](https://i-blog.csdnimg.cn/blog_migrate/80fb031dcf4ba262be1e453e57cc43eb.png)

![](https://i-blog.csdnimg.cn/blog_migrate/a46e54b35d32ce1ad204923fb9e875b4.png)

![](https://i-blog.csdnimg.cn/blog_migrate/f9073262e158963462471746d9b73cb5.png)

![](https://i-blog.csdnimg.cn/blog_migrate/7f6582ac7494d5bd6ac56e872bf0e64c.png)

![](https://i-blog.csdnimg.cn/blog_migrate/5c1194b1ab142a8a6604064a9d30c46a.png)

![](https://i-blog.csdnimg.cn/blog_migrate/02cf412e4f4dca286e89a2304aa587bd.png)

![](https://i-blog.csdnimg.cn/blog_migrate/a20d3f02ef667ab442130fe63bf2fee7.png)

# 6. Project Porting Instructions

## Vivado Version Mismatch Handling

1: If your vivado version is the same as the project vivado version, open the project directly;

2: If your vivado version is lower than the project vivado version, open the project and click File -> Save As;

But this method is not reliable. The most reliable method is to upgrade your vivado version to the project vivado version or higher;

3: If your vivado version is higher than the project vivado version, the solution is as follows: After opening the project, you will find that the IPs are all locked, as follows: At this time, the IP needs to be upgraded, as follows:

![](https://i-blog.csdnimg.cn/blog_migrate/bc48ac9fcff3ccf75afc3b8c93903943.png)

![](https://i-blog.csdnimg.cn/blog_migrate/5339765854d33895fd1ef5f32b7c7316.png)

![](https://i-blog.csdnimg.cn/blog_migrate/2ac63999d842a4c6fb1d7380d6ca5e97.png)

![](https://i-blog.csdnimg.cn/blog_migrate/89ba314f110850af150597ba2bc53bc5.png)

![](https://i-blog.csdnimg.cn/blog_migrate/927dd0bd87ca3d4e31ff5dfd91915c65.png)

## FPGA Model Mismatch Handling

If your FPGA model is different from mine, you need to change the FPGA model, as follows: After changing the FPGA model, you also need to upgrade the IP. The IP upgrade method has been described above;

![](https://i-blog.csdnimg.cn/blog_migrate/bfd4a4312f7a07d96dbdf352ca7cdf56.png)

![](https://i-blog.csdnimg.cn/blog_migrate/62e7842d8f47097e251eab0531279f6c.png)

![](https://i-blog.csdnimg.cn/blog_migrate/1a056eeffb8fd0c0e59755520973eb2c.png)

## Other Notes

1: Since the DDR of each board is not necessarily the same, the MIG IP needs to be configured according to your own schematic. You can even delete the MIG of my original project and re-add the IP and reconfigure it;

2: Modify the pin constraints according to your own schematic; just modify the xdc file;

3: To port from pure FPGA to Zynq, you need to add a Zynq soft core to the project;

# 7. On-Board Debug and Verification

IMX291/IMX290 camera, a cheap one costing over 100 yuan on Taobao.

Instructions on the porting method: 1. The vivado version of this project is 2020.2. If opened with a lower version, problems may occur even after Save As. If opened with a higher version, upgrade the IP and theoretically no problem will occur. This is also a manifestation of vivado software getting worse after Xilinx was acquired by AMD, so it is recommended to use vivado2020.2 to open and use this project;

2. The source code of each functional module and the IP of this project are all placed in the top-level file. Please do not delete any of the files, otherwise the compilation will not pass;

![](https://i-blog.csdnimg.cn/blog_migrate/0cafcc1301870cbe43a2efc87ea4f080.png)

The project runs as follows:

![](https://i-blog.csdnimg.cn/blog_migrate/715f35639550fddc80a5f5d9a9d2cb57.png)

![](https://i-blog.csdnimg.cn/blog_migrate/05175ae3ec2b7784dd9b565c04d1fb0d.png)

# 8. Bonus: Obtaining the Project Code

Bonus: Obtaining the project code. The code is too large to be sent by email, so it is sent via a Baidu Netdisk link. Data acquisition method: private message, or the business card at the end of the article.

The Netdisk materials are as follows:

![](https://i-blog.csdnimg.cn/blog_migrate/8515bad6342cde86db1763a3240a0dd3.png)

The project code can be purchased directly on Taobao (Alibaba Group);

The purchase link is as follows:

[Click to purchase](https://item.taobao.com/item.htm?ft=t&id=711037641178)

# Related Links

Master index of all my FPGA project sources -- find the project you want quickly:

https://blog.csdn.net/qq_41667729/article/details/136248861

My Taobao (Alibaba Group) storefront:

https://shop383361986.taobao.com/category.htm?spm=pc_detail.30350276.shop_block.dshopinfo.23f27dd68UlkDT&topIds=705256298361
