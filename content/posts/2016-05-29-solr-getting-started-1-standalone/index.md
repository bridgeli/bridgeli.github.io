---
aliases:
  - "/posts/2016-05-29-全文索引服务solr入门一之单机版版服务器搭建/"
title: 全文索引服务solr入门一之单机版服务器搭建
author: Bridge Li
type: post
date: 2016-05-29T14:24:39+00:00

categories:
  - 全文索引
tags:
  - Lucene
  - solr

---
一直对全文索引很感兴趣，但由于工作上一直没用到，所以就没有上心去看，有一次闲着无聊，偶然发现传智播客的公开课上有一节讲这个的，听了一下还不错，于是整理成笔记，供老夫和其他朋友需要的时候参考。
老夫相信看这篇文章的人对solr一定有所了解，不了解的请用Google百度一下，所以虽然是一个系列，但这里老夫只会讲怎么用，争取让看了这个系列文章的人能里面先跑起来，好了，下面直接切入主题。

一. solr的安装与配置

1. solr的运行环境

① . 需要安装jdk，要求jdk的版本为1.7.0以上版本。
② . Tomcat要求7以上版本。
③ . 操作系统：linux、windows都可以。

2. Solr和tomcat的集成

① . 安装jdk、安装tomcat
② . 把solr-4.10.4.zip包解压。

[![solrserver](solrserver-300x243.png)][1]

③ . 把dist目录下的solr-4.10.3.war文件放到tomcat下webapp目录下。改名为solr.war。改名不是必须的，为了方便访问。
④ . 解压war包。启动tomcat自动解压。
⑤ . 把solr.war删除。删除war包时要关闭tomcat。
⑥ . 把D:tempsolr-4.10.3examplelibext目录下的所有的jar包添加到solr工程中。D:tempapache-tomcat-7.0.53webappssolrWEB-INFlib
⑦ . 创建一个solrhome（solr所有配置文件存放的目录）。

[![solrhome](solrhome-300x198.png)][2]

把sorl文件夹复制到其他路径下，改名为solrhome，改名的目的是为了便于理解。
⑧. 告诉sorl服务器solrhome的位置。

[![solrxml](solrxml-300x88.png)][3]

修改solr工程的web.xml文件。
D:tempsolrhomecollection1：索引库存放的位置。

[![solrconf](solrconf-300x278.png)][4]

⑨ . 启动tomcat。
访问：http://localhost:8080/solr，如果看到下面这个界面，那么就是成功了

[![solrsucess](solrsucess-300x141.png)][5]

至此一个单机版的solr服务器就搭建起来了，比较简单，接下来的第二篇会老夫会介绍这个服务器搭建起来以后怎么玩

 [1]: solrserver.png
 [2]: solrhome.png
 [3]: solrxml.png
 [4]: solrconf.png
 [5]: solrsucess.png