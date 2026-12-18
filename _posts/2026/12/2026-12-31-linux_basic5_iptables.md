---
layout: post
tags: [linux]
title: "linux Ⅴ：iptables& dos"
author: wsxk
date: 2026-12-31
comments: true
---

- [1. linux 网络报文数据流图](#1-linux-网络报文数据流图)
  - [1.1 iptables](#11-iptables)
- [2. dos](#2-dos)



# 1. linux 网络报文数据流图<br>
![](https://raw.githubusercontent.com/wsxk/wsxk_pictures/main/2026-12-15/linux-netfilter.png)
PS: 由chatgpt 6.3 astra生成。<br>
yysy，有了AI后，学习东西相比以前快的多了，主要体现在ai可以很轻松帮你找出全景，这样你就能知道你的操作处于什么阶段，能够达成什么作用。<br>
图中画出了linux netfilter提供的5个hook点。<br>

## 1.1 iptables<br>
`iptables`即管理5个hook点需要做什么的命令工具。<br>
`iptables`可以管理5张linux表，不同的表格可以操纵的hook点也不一样，默认情况下（绝大多数）其实插入的是`filter`表格，详情如下:<br>

| 表 | PREROUTING | INPUT | FORWARD | OUTPUT | POSTROUTING |
|---|---|---|---|---|---|
| **filter** | ❌ | ✅ | ✅ | ✅ | ❌ |
| nat | ✅ | ✅ | ❌ | ✅ | ✅ |
| mangle | ✅ | ✅ | ✅ | ✅ | ✅ |
| raw | ✅ | ❌ | ❌ | ✅ | ❌ |
| security | ❌ | ✅ | ✅ | ✅ | ❌ |

以ipv4报文为例，在总图中走到接收ipv4报文时，流程图还能继续展开，实际的流程如下:<br>
![](https://raw.githubusercontent.com/wsxk/wsxk_pictures/main/2026-12-15/chain.png)

具体操作指令就不说了，可以直接请教各路AI大神。<br>
给个实例:<br>
```
iptables -I INPUT 1 -p tcp --dport 31337 -j DROP
无设置，默认加入filter表中
-I INPUT 1, 插入INPUT链，顺序为1
-p tcp 选择tcp协议
--dport 31337 目的端口为31337
-j DROP 执行丢弃操作
总结，即在收到tcp协议，目的端口为31337的报文时，丢弃。
```

# 2. dos<br>




<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-C22S5YSYL7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-C22S5YSYL7');
</script>