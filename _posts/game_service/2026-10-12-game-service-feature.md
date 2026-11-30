---
layout: second_template
title: 游戏服务器基础功能
category : game-service
tagline: "Supporting tagline"
tags : [game-service]
permalink: game-service-feature
---

游戏服务基础功能列表

* 架构要支持服务启动顺序，例如A服务依赖于B先启动完毕
* 时间工具，API例如获取当前时间的秒数、毫秒数、微秒数、纳秒，将当前时间转换为固定格式“yyyy-mm-dd hh:mm:ss”
* 高性能log工具，同步、异步，开源库有spdlog、glog
* 格式化字符串，开源库有fmt库
* 定时器、定时器管理器，API例如创建定时器、销毁定时器等，采用多层时间轮
* 对象池
* LRU列表
* 线程池
* 封装线程
* excel表格数据读取及数据管理，运行时从内存读取要高效，支持表格热更新
* 服务基础配置读取，基础配置文件格式有yaml、json、txt等，读取后对基础配置数据管理
* 服务TCP网络监听、连接、重连机制，已建立的网络连接管理器
* 服务注册与发现
* 网络消息号与协议绑定，协议处理函数的注册