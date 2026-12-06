---
layout: post
tags: [linux]
title: "linux Ⅳ：汇编基础&进程调试跟踪手段&函数调用约定&栈的布局"
author: wsxk
date: 2026-12-15
comments: true
---

- [0. 系统架构图](#0-系统架构图)
- [1. 汇编基础](#1-汇编基础)
  - [1.1 大端序和小端序](#11-大端序和小端序)
  - [1.2 寄存器的低字节表示方法](#12-寄存器的低字节表示方法)
- [2. 程序调试方法](#2-程序调试方法)
- [3. 函数调用约定](#3-函数调用约定)
- [4. 栈的布局](#4-栈的布局)

# 0. 系统架构图<br>
![](https://raw.githubusercontent.com/wsxk/wsxk_pictures/main/2026-4-26/mermaid-diagram.png)
由`chatgpt 6.2 astra`生成<br>

# 1. 汇编基础<br>
汇编还是得多练练，练多了这些指令就熟悉起来了，下面是一个汇编文件:<br>
```shell
# 汇编生成可执行文件、so的方法
as your_name.s -o your_name.o
ld your_name.o -o your_name # 通过链接库，生成elf可执行文件
ld --shared your_name.o -o your_name.so # 生成so共享库，供其他文件调用
```
```
.intel_syntax noprefix
#.global _start
#_start:
# open
#lea rdi, [rip+path]
#mov rsi, 0
#mov rax, 2
#syscall
# read
#mov rdi, rax
#mov rsi, rsp
#mov rdx, 128
#mov rax, 0
#syscall
# write
#mov rdi, 1 
#mov rsi, rsp
#mov rdx, rax
#mov rax, 1
#syscall

# cmp jne setz usage
#mov rax, qword ptr [rsp+16]
#cmp byte ptr [rax], 'p'
#jne fail
#cmp byte ptr [rax+1],'w'
#jne fail
#cmp byte ptr [rax+2],'n'
#jne fail
#setz dil 

# loop usage
#mov rsi, qword ptr [rsp+16]
#mov rdi, 0
#loop:
#cmp byte ptr [rsi+rdi],0
#je success
#inc rdi
#jmp loop

# exit
#success:
#mov rdi, 0
#mov rax, 60
#syscall
#fail:
#mov rdi, 1
#mov rax, 60
#syscall
#path:
#.asciz "/flag"

.global solve
solve:
# caller-saved
#push rax
#push rcx
#push rdx
#push rsi
#push rdi
#push r8
#push r9
#push r10
#push r11
#call rdi
#pop r11
#pop r10
#pop r9
#pop r8
#pop rdi
#pop rsi
#pop rdx
#pop rcx
#pop rax
#call rsi

# callee-saved
push rbx
push rbp
push r12
push r13
push r14
push r15
mov rbx, 0x1337
mov rbp, 0x1337
mov r12, 0x1337
mov r13, 0x1337
mov r14, 0x1337
mov r15, 0x1337
call rdi
pop r15
pop r14
pop r13
pop r12
pop rbp
pop rbx
ret 

# movabs rax, 0x1234567812345678
# movsx  rax, byte ptr [rdi] # 符号扩展，指在把少字节（例如1）的值扩展为多字节（例如2），需要保持符号不变。
# add rax, 42
# sub rax, 42
# xor rax, 42
# and rax, 0xff # mask
# or rax, 0x20 # 某位置1
# shl rax, 4 #逻辑左移
# shr rax, 4 #逻辑右移
# imul rax, 10 #乘法
# neg rax # 取负数
# div rcx # rdx:rax / rcx, rax得到商，rdx得到余数
```
## 1.1 大端序和小端序<br>
大端序指的是高字节优先（即高字节放低地址），小端序指低字节优先（即高字节放高地址）。x86架构用的是小端序。<br>
主要体现在从内存和寄存器互相取值时。<br>
比如内存里有如下内容: `0x12 0x34 0x56 0x78`,以小端序放到寄存器中，表达为`0x78563412`。<br>

## 1.2 寄存器的低字节表示方法<br>

```
register	least significant byte
rax	al
rbx	bl
rcx	cl
rdx	dl
rsi	sil
rdi	dil
rbp	bpl
rsp	spl
r8	r8b
r9	r9b
r10	r10b
r11	r11b
r12	r12b
r13	r13b
r14	r14b
r15	r15b
```

# 2. 程序调试方法<br>
笼统地说有3种:<br>
```
反汇编工具： objdump -d -M intel xxx.elf （-d是反汇编的意思，-M选择语法）
系统调用追踪： strace xxx.elf
gdb
```

# 3. 函数调用约定<br>
函数调用约定指当程序中的某个函数调用另一个函数时，需要以什么方式传递参数。<br>
linux遵守的约定顺序为:
```
rdi
rsi
rdx
rcx
r8
r9
多的压栈
```

**调用者保护寄存器(caller-saved)**：指在调用其他函数后，以下的寄存器内容在返回调用者后无法保证相同，需要调用者自己事先保存下来：rax，rcx, rdi, rsi, rdx, r8, r9, r10, r11.<br>

**被调用者保护寄存器（callee-saved）**：指该函数被其他函数调用后，如果修改了以下几个寄存器的值，那么需要事先保存这些寄存器的原本内容，以便函数在返回其他函数时能保证寄存器的值是不变的：rbx, rbp, r12, r13, r14, r15.<br>

# 4. 栈的布局<br>
栈是自下而上生长的，在程序启动时，内核会在栈上预先布置一些必备的环境变量/参数,如下图所示：<br>
```
     Address    │ Contents
   +────────────────────────+
   │ rsp + 0    │ 1         │ ◀─── argc
   +────────────────────────+
   │ rsp + 8    │ rsp + 128 │──┐  argv[0]: pointer to the program name
   +────────────────────────+  │
   │ rsp + 16   │ 0         │  │  NULL (end of argv)
   +────────────────────────+  │
   │ rsp + 24   │ rsp + 200 │──┼──┐  envp[0]: pointer to the first env var
   +────────────────────────+  │  │
   │ rsp + 32   │ 0         │  │  │  NULL (end of envp)
   +────────────────────────+  │  │
                               │  │
     Address    │ Contents     │  │
   +────────────────────────+  │  │
   │ rsp + 128  │ "/tmp/..."│◀─┘  │  the program name
   +────────────────────────+     │
   │ ...        │ ...       │     │
   +────────────────────────+     │
   │ rsp + 200  │ "FLAG=..."│◀────┘  the first env var: the `FLAG` variable
   +────────────────────────+
```
**由于env的缘故，启动程序时如果存在不同的环境变量，那么栈的环境也会跟着变化**<br>
**使用gdb调试时由于会自动在程序中添加环境变量，所以会导致gdb调试栈环境和实际程序运行的栈环境有些微的偏移差别，此时为了能够让gdb调试和程序实际运行的栈环境保持一致，咱们可以在实际运行程序时，执行`env -i pad={aabb...} program`，通过为program添加额外env，保持栈环境的一致**<br>


<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-C22S5YSYL7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-C22S5YSYL7');
</script>
