---
layout: post
title: "Cryptography Ⅱ：常见密码算法的使用场景和缺陷(todo)"
tags: [crypto]
date: 2027-1-11
author: wsxk
comments: true
---

- [衡量密码算法安全性的方法](#衡量密码算法安全性的方法)
- [1. xor的技巧: strxor](#1-xor的技巧-strxor)
- [2. One-Time Pad的缺陷](#2-one-time-pad的缺陷)
- [3. AES-ECB的缺陷](#3-aes-ecb的缺陷)
  - [3.1 IND-CPA](#31-ind-cpa)

PS: 对[Cryptography](https://wsxk.github.io/crypto_basic/)的一些扩充解释和学习<br>

# 衡量密码算法安全性的方法<br>


- 机密性（安全目标）
  - IND（形式化安全定义）
    - IND-KPA（已知明文攻击下的不可区分性）
    - IND-CPA（选择明文攻击下的不可区分性）
    - IND-CCA（选择密文攻击下的不可区分性）
- 完整性（安全目标）
- 真实性（安全目标）

**Ciphertext Indistinguishability（IND）（密文不可区分性）是机密性（Confidentiality）的一种形式化安全定义。**<br>
已知明文攻击指：攻击者已知部分明文及其对应的密文<br>
选择明文攻击指：攻击者可以主动选择任意明文，并获得其对应的密文<br>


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
当然，真实性也无法保证。<br>

# 3. AES-ECB的缺陷<br>
## 3.1 IND-CPA<br>
aes-ecb模式在选择明文攻击下面是无法抵抗的。<br>




<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-C22S5YSYL7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-C22S5YSYL7');
</script>