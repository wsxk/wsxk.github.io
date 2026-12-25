---
layout: post
tags: [无线网络安全]
title: "嵌入式设备：安全启动概览"
author: wsxk
date: 2027-01-01
comments: true
---

- [1. 安全启动(secure boot)的目的](#1-安全启动secure-boot的目的)
- [2. 安全启动的核心机制](#2-安全启动的核心机制)
- [3. 安全启动的保护对象](#3-安全启动的保护对象)

学习学习安全启动的神秘机制。<br>

# 1. 安全启动(secure boot)的目的<br>
安全启动的目的其实很简单，**保证设备在上电后，执行的是经过授权且未被篡改的代码**<br>
换句话说，安全启动保护的是存储在设备上的文件和代码，主要保证真实性和完整性。<br>

# 2. 安全启动的核心机制<br>
安全启动特性之所以能够保护存储在设备上的设备不被篡改，**是因为依赖了硬件的物理特性来限制篡改**<br>
安全启动简单来说可以分成2部分:<br>
```
1. OTP(one-time programmable):一次性可编程存储器，存储不会被修改的数据，通常会存储厂商的公钥的hash，以及设备根密钥
   efuse就是OTP的一种实现方式。

2. BootRom： 集成在Soc的Mask ROM（掩膜只读存储器），这种存储器的数据是由芯片的物理电路结构决定，制作完成后，内容也是无法被篡改的，里面通常存放固件包的验签流程代码。
```
核心流程是在设备上电时，通过bootrom先验证bootloader没有被篡改，随后层层验签，确保被执行的代码都是没有被篡改的。<br>


# 3. 安全启动的保护对象<br>
本质上是保护需要在设备上被执行的代码:bootrom（Mask ROM）不可被篡改，不在此列。<br>
```
1. nor flash（Soc外）： 里面通常放着bootloader
2. nand flash（Soc外）： 里面通常放着kernel，文件系统，业务逻辑软件

顺便附上一块板子的逻辑结构：

┌──────────────── PCB 主板 ─────────────────┐
│                                          │
│  ┌────────── SoC ──────────┐             │
│  │ CPU                     │             │
│  │ BootROM(不可被篡改)      │             │
│  │ eFuse(不可被篡改)        │             │
│  │ SRAM(缓存)               │             │
│  │                         │             │
│  │ SPI控制器 ───────────────┼── SPI NOR(nor flash，放着bootloader)│
│  │ eMMC控制器 ──────────────┼── eMMC(nand flash，硬盘)  │
│  │ DDR控制器 ───────────────┼── DDR(内存)       │
│  └─────────────────────────┘             │
│                                          │
└──────────────────────────────────────────┘
```











<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-C22S5YSYL7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-C22S5YSYL7');
</script>