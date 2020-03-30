# 第2节 入门仪式：Hello World
> 该文档由 **杨仕航**、**庞博**，于2020年3月27号编写。<br>
教程地址：https://www.bilibili.com/video/BV1KW411h73s<br>
代码地址：https://github.com/HaddyYang/django2.0-course

## 本节课概要
本节课主要通过打开首页输出“Hello World”作为入门仪式，快速入门Django。<br>
其中包含Django如何创建项目、Django的项目目录结构、基本的Http协议内容（这个很重要）和刚创建Django项目的一些细节内容。

## 本节课内容
![第2节的思维导图](./minds/02.png)

## 知识点时间轴速查
（该时间点是教程视频的时间点，可以通过它快速定位查找）
1. **[00:41]** Hello World 的由来
2. **[01:26]** Django创建项目
3. **[04:42]** Django项目基本结构
4. **[04:53]** 基本Http协议内容：响应请求
5. **[07:37]** 初次配置url路由
6. **[11:35]** 第1个请求的处理方法
7. **[15:45]** 启动Django本地服务
8. **[19:18]** url路由使用正则表达式
9. **[21:26]** 进入Django后台管理
10. **[23:10]** 初始化数据库
11. **[24:11]** 创建超级管理员

## 关键知识
1. 创建Django项目的命令<br>
```django-admin startproject <项目名>```

## 参考文档
1. [Django官网：编写你的第1个Django应用](https://docs.djangoproject.com/zh-hans/2.0/intro/tutorial01/)

## 常见问题
**Q1. Django的Admin管理后台如何汉化？**<br>
答：需要在settings.py文件配置语言：```LANGUAGE_CODE = 'zh-hans'```<br>
可参考[番外篇：Django admin全面汉化](https://www.bilibili.com/video/BV1W4411a7MU)
