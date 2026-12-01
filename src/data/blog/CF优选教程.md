---
author: XJJ
pubDatetime: 2026-11-29T20:01:35Z
modDatetime: 2026-11-29T20:01:35Z
title: CF网站优选教程1.0
slug: cfpro-1.0
featured: true
draft: false
tags:
  - 教程
  - 学习
description:
  快速教会你如果优选你的网站，后续会增加其他服务优选教程
---

**前情提要：操作有风险，建议使用小号测试**
**前情提要：操作有风险，建议使用小号测试**
**前情提要：操作有风险，建议使用小号测试**
## 0.准备与带入
- 一台VPS
- 两个域名（aaa.com是访问域名，bbb.com是辅助域名）
- 优选域名
    - 推荐使用`saas.sin.fan` `cf.090227.xyz` `cloudflare.182682.xyz`
- 一张信用卡
Cloudflare默认给我们的ip非常慢，不管是网站访问还是用作代理，所以这里我们可以使用优选的方法来“加速”网站和你的业务。主要的结构就是下面的东西。
```
用户 (海外或大陆)
         |
         v
第三方 DNS 服务商 (例如阿里云, 华为云的解析服务)
         |
         v
├── 海外用户返回 Cloudflare 分配的IP
└── 大陆用户返回 自定义的 Cloudflare IP
         |
         v
用户访问对应节点, 实现优化
```
这里引用了`https://www.nodeseek.com/post-482620-1`的结构。
其实在这里第三方DNS服务商是很有用的，因为CF会检查CNAME是否C到了优选域名（如果不理解没有影响）

# 1.配置两个域名
### 1.1 托管辅助域名到CF
你的辅助域名要托管到CF，相信这个步骤你是可以独自完成的。之后在DNS管理界面创建一个指向你VPS的A记录，要开始`小黄云`
我这里的例子`back.bbb.com`
![](https://cdn.xjj.sh/img/2026/11/28/cce700893b71f5d6.png)
### 1.2 配置访问域名
第三方DNS我推荐Dnspod，也就是腾讯家的DNS。域名是`https://console.dnspod.cn/`
注册完成账号之后开始托管访问域名，例子是`aaa.com`。
直接输入你的辅助域名，之后点击下一步
![](https://cdn.xjj.sh/img/2026/11/28/9b2626eacbf3fc09.png)
在第二个页面腾讯会扫描已有的DNS记录，我们直接跳过，之后到下面这一页。
在域名注册商修改DNS服务器，要输入**腾讯给你的NS服务器**
![](https://cdn.xjj.sh/img/2026/11/28/d515e4218b10946e.png)
稍等10-30分钟之后配置完成。
### 1.3 配置SSL/TLS
搜索SSL进入此页面点击`配置`进入
![](https://cdn.xjj.sh/img/2026/11/28/d9141e1e7c3c7512.png)
选为`灵活`，保存
![](https://cdn.xjj.sh/img/2026/11/28/5420db923c0cc650.png)

# 2.配置自定义主机名
### 2.1 配置回退源
搜索`自定义主机名`，先添加回退源，填入`back.bbb.com`，也就是你在[1.1](#11-托管辅助域名到cf)配置的域名。配置成功后又个会显示`有效`
![](https://cdn.xjj.sh/img/2026/11/28/8f59b0f6f097b637.png)
### 2.2 配置主机名
在这里添加主机名
![](https://cdn.xjj.sh/img/2026/11/28/3bd48bc4f3f9aa98.png)
自定义主机名写用户的访问域名（比如`user.aaa.com`）
TLS可以选1.0，也可以选1.2。剩下的不用输入，之后点击保存
![](https://cdn.xjj.sh/img/2026/11/28/a059aba482f1b364.png)
### 2.3 配置“证明”
上面创建完成之后就会显示下面的节目。但是两个”有效“都应该是无效或者其他状态。
![](https://cdn.xjj.sh/img/2026/11/28/05ed11ec5e5f8e38.png)
点开详情会显示这些东西
![](https://cdn.xjj.sh/img/2026/11/28/e560688d4df80025.png)
之后打开你的第三方DNS，我这里是Dnspond。
在主机记录填入前面给你的`_acma-chllenge`和`_cf-custom-hostname`的名称，记录值填入验证值
每一个验证都要创建自己的TXT条目
![](https://cdn.xjj.sh/img/2026/11/28/64f51ef436b378f6.png)
完成之后就等亿会会就会变成上面图片的状态。
如果其中一个很久都显示无效，就把这个验证记录删除，之后再次添加；或者把这个主机名删除，再次重复步骤。

# 3.配置境内外DNS
### 3.1 配置境外
在Dnspod里面配置境外DNS。腾讯的DNS有bug所以你要先填入一个`默认`的DNS记录
选择CNAME，主机记录填入`user.aaa.com`，记录值填入`back.bbb.com`，创建。
之后在添加一个`境外`的记录，重复上面操作。
![](https://cdn.xjj.sh/img/2026/11/28/4d2873db90df49e0.png)
### 3.2 配置境内
保留上面`默认`的记录。新建的一个`境内`的CNAME，主机记录填入`user.aaa.com`，记录值填入`saas.sin.fan` `cf.090227.xyz` `cloudflare.182682.xyz` 你自己选择其一即可
创建完之后把`默认`的这条删除
![](https://cdn.xjj.sh/img/2026/11/28/1929ee8c1b81c6e0.png)
### 3.3 检查
如果上面全部的步骤成功，那么你已经完成了，自己配置下443端口就行了

# 4.效果展示
<figure>
  <img
    src="https://cdn.xjj.sh/img/2026/11/28/0137f1a4ca1a18b5.png"
  />
  <figcaption class="text-center">
    虽然并不是全国深绿，但是小站还是非常非常够用了
  </figcaption>
</figure>
如果说是有特殊业务的，他们一般都是自建优选域名了，应该不会这么少ip

### 小结
优点：快，绿
缺点：不一定100%深绿，可能封号。晚上不咋地，白天可以起飞