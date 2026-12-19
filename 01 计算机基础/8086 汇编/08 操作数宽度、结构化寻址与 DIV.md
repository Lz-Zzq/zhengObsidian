---
aliases:
  - "8 数据处理的两个基本问题"
  - "DIV 除法"
  - "DUP"
  - "实验 7"
  - "Power idea"
tags:
  - 基础/汇编
---

# 操作数宽度、结构化寻址与 DIV

面对一条指令，先问**数据在哪里**，再问**要取多长**。前一个问题决定如何寻址，后一个问题决定读写几个字节、指针下一步移动多远。

| 快速定位 | 读程序时做的标记 |
| --- | --- |
| [[08 操作数宽度、结构化寻址与 DIV#寻址方式总表\|地址]] | 框出段、基址、变址和常量 |
| [[08 操作数宽度、结构化寻址与 DIV#怎样确定操作数宽度\|宽度]] | 标出 BYTE、WORD、DWORD 或寄存器宽度 |
| [[08 操作数宽度、结构化寻址与 DIV#DIV 与商和余数\|除法]] | 分开写被除数、除数、商和余数 |
| [[08 操作数宽度、结构化寻址与 DIV#实验 7 · 按记录组织数据\|结构化数据]] | 画一行记录的字段布局和步长 |

## 记号约定

我们定义描述性符号： reg 与 sreg

reg集合包括：ax,bx,cx,dx,ah,al,bh,bl,ch,cl,dh,dl,sp,bp,si,di

sreg集合包括：ds,ss,cs,es

## BX、BP、SI 和 DI

前面三个寄存器我们已经用过了，现在总结

如下指令都是对的

```asm
mov ax,[bx]
mov ax,[bx+si]
mov ax,[bx+di]
mov ax,[bx]
mov ax,[bp+si]
mov ax,[bp+di]
```

下面指令是错误的

```asm
mov ax,[ax]
mov ax,[cx]
mov ax,[dx]
mov ax,[ds]
```

在[...]中，这四个寄存器可以单个出现，或只能以4中组合出现：bx和si,bx和di、dp和si、dp和di。比如下面的指令是正确的

```asm
mov ax,[bx]
mov ax,[si]
mov ax,[di]
mov ax,[bp]
mov ax,[bx+si]
mov ax,[bx+di]
mov ax,[bp+si]
mov ax,[bp+di]
mov ax,[bx+si+idata]
mov ax,[bx+di+idata]
mov ax,[bp+si+idata]
mov ax,[bp+di+idata]
```

下面指令是错误的

```asm
mov ax,[bx+bp]
mov ax,[si+di]
```

## 操作数的三个来源

处理可以大致分为三类：读取，写入，运算。机器并不关心数据多少，而关心指令执行的前一刻，他将要处理的数据所在的位置。指令在执行前，所要处理的数据可以在3个地方：CPU内部，内存，端口（端口将在后面的课程中进行讨论）

指令举例

| 机器码      | 汇编指令        | 指令执行前数据的位置  |

| -------- | ----------- | ----------- |

| 8E1E0000 | mov bx,[0] | 内存，ds:0 单元  |

| 89C3     | mov bx,ax   | CPU内部，ax寄存器 |

| BB0100   | mov bx,1    | CPU内部，指令缓冲器 |

## 立即数、寄存器和内存的写法

汇编语言中三个概念来表达数据位置：

### 立即数

对于直接包含在机器指令中的数据（执行前在CPU的指令缓冲器中），在汇编语言中称为立即数（idata），在汇编指令中直接给出

```asm
mov ax,1
add bx,200h
or bx,00010000b
mov al,'a'
```

### 寄存器

指令要处理的数据在寄存器中，在汇编指令中给出相应的寄存器名

```asm
mov ax,bx
mov ds,ax
push bx
mov ds:[0],bx
push ds
mov ss,ax
mov sp,ax
```

### 段地址和有效地址

指令要处理的数据在内存中，在汇编指令中可用[x]的格式给出EA,SA在某个段寄存器中。

存放段寄存器可以是默认的，比如：

```asm
mov ax,[0]
mov ax,[di]
mov ax,[bx+8]
mov ax,[bx+si]
mov ax,[bx+si+8]
等指令，段地址默认在ds中
mov ax,[bp]
mov ax,[bp+8]
mov ax,[bp+si]
mov ax,[bp+si+8]
等指令，段地址默认在ss中
```

存放段地址的寄存器也是可以先行给出的：

```asm
mov ax,ds:[bp]
mov ax,es:[bx]
mov ax,ss:[bx+si]
mov ax,cs:[bx+si+8]
```

## 寻址方式总表

当数据存放在内存中的时候，我们可以用多种方式来给定这个内存单元的偏移地址，这种定位内存单元的方法一般被称为寻址方式。

> [!example]- 原图 · 寻址方式与有效地址
> ![[4a6bf8968f39304d0a40347965b1767.jpg|680]]

## 怎样确定操作数宽度

8086的指令可以处理两种尺寸的数据，byte与word。所以在机器指令中要指明，指令进行的是字操作还是字节操作。

### 用寄存器确定大小

下列字操作：

```asm
mov ax,1
mov bx,ds:[0]
mov ds,ax
mov ds:[0],ax
inc ax
add ax,1000
```

字节操作

```asm
mov al,1
mov al,bl
mov al,ds:[0]
mov ds:[0],al
inc al
add al,100
```

### 用 BYTE PTR 或 WORD PTR 指明大小

例如，下面指令中，用word ptr指明了指令访问的内存单元是一个字单元

```asm
mov word ptr ds:[0],1
inc word ptr [bx]
inc word ptr ds:[0]
add word ptr [bx],2
```

字节单元

```asm
mov byte ptr ds:[0],1
inc   byte ptr [bx]
inc   byte ptr ds:[0]
add  byte ptr [bx],2
```

在没有寄存器参与的内存单元访问指令中，用word ptr 或 byte ptr显性的指明索要访问的内存单元的长度是很有必要的。

### 由指令约定大小

有些指令默认访问的是字单元还是字节单元，比如 push 只进行字操作

## 把多种寻址方式放在一起

公司名称：DEC

总裁姓名：Ken Oslen

排名：137

收入：40

著名产品：PDP

> [!example]- 原图 · 多字段数据的结构
> ![[4856c61e01b7c58b46b231846552933.jpg|680]]

```asm
mov ax seg
mov ds,ax
mov bx,60h    ;记录首地址送入bx

mov word ptr [bx].0ch,38    ;排名字段改为38
add word ptr [bx].0eh,70    ;增加70亿美元

mov si,0
mov byte ptr [bx].10h[si],'V'
inc si
mov byte ptr [bx].10h[si],'A'
inc si
mov byte ptr [bx],10h[si]
```

## DIV 与商和余数

div是除法指令

1. 除数：有8位和16位两种，在一个reg或内存单元中
2. 被除数：默认放在AX或DX和AX中，如果除数为8位，被除数则16位，默认在ax中存放，如果除数为16位，被除数则32位，在DX和AX中存放，DX存放高16位，AX存放低16位。
3. 结果：如果除数为8位，则AL存储除法操作的商，AH存储除法操作的余数；如果除数为16位，则AX存储除法操作的商，DX存储除法操作的余数

格式如下

> [!example]- 课堂代码 · DIV 与商和余数
> ```asm
> div reg
> div 内存单元
> 现在，我们可以用多种方法来表示一个内存单元了，比如：
> div byte ptr ds:[0]
> 含义：
> (al) = (ax)/((ds)*16+0)的商
> (ah) = (ax)/((ds)*16+0)的余数
>
> div word ptr es:[0]
> 含义：
> (dx*10000得到高位数据，10000代表了低位空间的长度+1要表示更高位则需要使用该方法
> 二进制 (dx) * 0001 0000 0000 0000 0000)
> (ax)=[(dx)*10000H+(ax)]/((es)*16+0)的商
> (dx)=[(dx)*10000H+(ax)]/((es)*16+0)的余数
>
> div byte ptr [bx+si+8]
> 含义：
> (al) = (ax)/((ds)*16+(bx)+(si)+8)的商
> (ah) = (ax)/((ds)*16+(bx)+(si)+8)的余数
>
> div word ptr [bx+si+8]
> 含义：
> (ax)=[(dx)*10000H+(ax)]/((ds)*16+(bx)+(si)+8)的商
> (dx)=[(dx)*10000H+(ax)]/((ds)*16+(bx)+(si)+8)的余数
> ```

编程，利用除法指令计算100001/100

分析：被除数100001大于65535，不能用ax寄存器存放，只能用ax与ax两个寄存器联合存放，要进行16位除法，除数100小于255，可以在一个8位寄存器中存放，但是被除数是32位的，除数应该16位，所以要用一个16位寄存器来存放。

```asm
mov dx,1
mov ax,86A1H       ;(dx）*10000H + 1
mov bx,100
div bx
```

1001/100

```asm
mov ax,1001
mov bl,100
div bl
```

## DD 定义双字

前面我们使用db和dw定义字节型数据和字型数据。dd是用来定义dword（double word 双字类型数据）比如：

```asm
data segment
db 1
dw 1
dd 1

db是01H，在data:0处，占用1个字节
dw是0001H，在data:1处，占一个字
dd占用数据00000001H，在data：3处，占2个字
```

> [!example]- 原图 · 双字数据布局
> ![[c47d3ce9504d2d34fcae3fbd508a7d9.jpg|680]]

## DUP 重复定义

dup是一个操作符，在汇编语言中同db，dw，dd一样，也是由编译器识别处理的符号，它是和db，dw，dd等数据定义伪指令配合使用的，用来进行数据的恢复：

`db 3 dup(0)`

定义了三个字节，他们值都是0，相当于db 0，0，0

`db 3 dup (0,1,2)`

定义了9个字节，他们是0，1，2，0，1，2，0，1，2，相当于db 0,1,2,0,1,2,0,1,2。

`db 3 dup ('abc','ABC')`

同样定义了 三次括号中的内容

db 重复次数 dup（重复的内容）

## 实验 7 · 按记录组织数据

> [!example]- 原图 · 实验 7 的数据和任务
> ![[721467324b9fcf90e234e80d012d194.jpg|680]]

> [!example]- 课堂代码 · 结构化数据处理程序
> ```asm
> assume cs:code,ds:table,es:data,ss:stack
>
> code segment
>
> data segment
>
> 	;21年的21个字符串
> 	db '1975','1976','1977','1978','1979','1980','1981','1982','1983'
> 	db '1984','1985','1986','1987','1988','1989','1990','1991','1992'
> 	db '1993','1994','1995'
>
> 	;21年公司总 收入的21个word数据
> 	dd 16,22,382,1356,2390,8000,16000,24486,50065,97479,140417,197514
> 	dd 345980,590827,803530,1183000,1843000,2759000,3753000,4649000,5937000
>
> 	;21年公司雇员人数的21个word型数据
> 	dw 3,7,9,13,28,38,130,220,476,778,1001,1442,2258,2793,4037,5635,8226
> 	dw 11542,14430,15257,17800
>
> data ends
>
> stack segment
>
> 	;定义一段栈空间
> 	dw 0,0,0,0,0,0,0,0
>
> stack ends
>
> table segment
>
> 	db 21 dup ('year summ ne ?? ')
>
> table ends
>
> start:
>
> 	mov ax,table
> 	mov ds,ax           ;ds指向table数据段地址
>
> 	mov bx,0            ;设置bx寄存器指向结构型数据偏移地址（table）
> 	mov si,0            ;设置si指向table元素  idata定位table数据项
> 	mov di,0            ;设置di指向data偏移地址，idata定位首地址
>
> 	mov ax,stack        ;初始化栈
> 	mov ss,ax
> 	mov sp,8
>
> 	mov ax,data
> 	mov es,ax           ;将es段寄存器指向data段地址
>
> 	mov cx,21	    ;总循环数
>
>      s:
> 	push cx             ;将地址先存放入栈中
> 	push di             ;将data偏移地址压入栈
>
> 	;年份
> 	mov si,0
> 	mov cx,2
>     s0:
>
> 	mov ax,es:[di].0    ;将前两个值存储至ax中    段前缀数据只能传送到寄存器中，偏移地址只能是bx bp si di这种寄存器
> 	mov [bx].0[si],ax   ;将ax中的年份每两个放入table中
> 	add si,2            ;字型数据后移2位
> 	add di,2            ;字型数据后移2位
> 	loop s0
> 	;-----------------------------------------------
>
> 	;收入
> 	mov cx,2
>     mov si,0
> 	pop di               ;di上面已经被改变，我们拿出栈中的di
> 	push di              ;拿出之后立刻压栈
>     s1:
>
> 	mov ax,es:[di].84    ;将收入放入ax,
> 	mov [bx].5[si],ax    ;将收入放入table
> 	add di,2	     ;每次传送的是字形数据 应该+2来传送下一个数据
> 	add si,2	     ;字型数据，后移2位
>
> 	loop s1
> 	;-----------------------------------------------
>
> 	;雇员
> 	pop di                ;di已经被改变，拿出栈中di覆盖
> 	push di               ;拿出后立刻压栈保存di
>     mov si,0
> 	mov ax,di             ;将偏移地址取出放入ax
> 	mov dl,2
> 	div dl                ;雇员进行16位操作，需要后移2位，而年份与收入是32位操作，会向后移动4位，所以需要左移2位
> 	mov di,ax             ;将偏移地址存入di
> 			      ;----或者可以直接添加寄存器，每次单独后移2位----
>
> 	mov ax,es:[di].168     ;雇员人数放入ax
> 	mov [bx].10[si],ax     ;雇员放入tabel内存空间
>
> 	;-----------------------------------------------
>
> 	;人均收入
> 	mov si,0              ;错误的设置可能会导致读取了错误的空间，div指令会无法识别处理数据导致死机
> 	mov ax,[bx].5[si]     ;低位直接放入ax
> 	add si,2	      ;高位偏移地址
> 	mov dx,[bx].5[si]     ;高位放入dx
> 	mov si,0
> 	mov cx,[bx].10[si]    ;雇员值放入cx中，内存空间无法直接使用div
> 	div cx                ;结果放入ax中
> 	mov [bx].13[si],ax
>
> 	;-----------------------------------------------
>
> 	pop di                ;取出栈中偏移地址覆盖
> 	add di,4              ;将data整体偏移地址向后移4位
>
> 	pop cx                ;将保存的值弹栈到cx上,覆盖cx
> 	add bx,16             ;将行数+1 （偏移地址后移16位）
>
> 	loop s                ;loop 对cx-1
>
> 	;编程中遇到了di移位不统一问题，遇到了保留si值的问题 di移位不统一使用了/解决 si值保留使用了栈
>
> 	mov ax,4c00h
> 	int 21h
>
> code ends
> end start
> ```

大数除法和数值显示的程序见 [[10 CALL、RET 与子程序设计#任务二 · 处理大数除法|实验 10 的第二项]]，推导见 [[12 汇编附注与栈传参#把双字除法拆成两步|除法附注]]。

---

[[07 数组寻址与字符转换|← 数组寻址与字符转换]] · [[00 8086 汇编索引|8086 汇编索引]] · [[09 JMP、条件转移与相对位移|JMP、条件转移与相对位移 →]]
