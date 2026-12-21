---
layout: post
title: "Cryptography Ⅱ：strxor"
tags: [crypto]
date: 2027-1-11
author: wsxk
comments: true
---

- [1. xor的技巧: strxor](#1-xor的技巧-strxor)
- [2. One-Time Pad的缺陷](#2-one-time-pad的缺陷)

PS: 对[Cryptography](https://wsxk.github.io/crypto_basic/)的一些扩充解释和学习<br>

# 1. xor的技巧: strxor<br>
python有个好用的库，`pycryptodome`，里面有个字符串级别直接异或的好东西（我靠，我现在才知道！<br>
```python
from Crypto.Util.strxor import strxor
strxor(b"vLYAhnMOnI", b"&#)#&!!$$%")
# b'PopbNOlkJl'
```

# 2. One-Time Pad的缺陷<br>
one-time pad（一次性密码本）被证明是安全的，但是其实指的是**机密性，即给定密文，很难通过爆破的方式去还原密钥，破解明文。**<br>
但是OTP是无法保证完整性的，即**即使密文被篡改，无法发现被篡改的痕迹**，还有一点，**因为xor本身的机制，导致给定一个已知的明密文对，就能够还原出密钥key**<br>





<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-C22S5YSYL7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-C22S5YSYL7');
</script>