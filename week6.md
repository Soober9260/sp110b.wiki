## gcc
```gcc -S footbar.c -o foobar_mac.s ```

```gcc -S --verbose-asm footbar.c -o foobar_mac.s ```  #組合語言會詳細註解

```gcc -O3 ```       #可以對程式碼進行優化，讓程式碼變到最短

```gcc -c -fPIC ```  #讓程式碼不用重新定位
## x86組合語言

第1個參數: rax、第2個參數: rdi、第3個參數: rdx、第4個參數: rcs、第5個參數: r7、第6個參數: r8

第6個之後放在stack

x86的函數回傳值是rdx
***

* hello.s 組合語言
```
# ----------------------------------------------------------------------------------------
# Writes "Hello, World" to the console using only system calls. Runs on 64-bit Linux only.
# To assemble and run:
#
#     gcc -c hello.s && ld hello.o && ./a.out
#
# or
#
#     gcc -nostdlib hello.s && ./a.out
# ----------------------------------------------------------------------------------------

        .global _start

        .text
_start:
        # write(1, message, 13)
        mov     $1, %rax                # system call 1 is write
        mov     $1, %rdi                # file handle 1 is stdout
        mov     $message, %rsi          # address of string to output
        mov     $13, %rdx               # number of bytes
        syscall                         # invoke operating system to do the write

        # exit(0)
        mov     $60, %rax               # system call 60 is exit
        xor     %rdi, %rdi              # we want return code 0
        syscall                         # invoke operating system to exit
message:
        .ascii  "Hello, world\n"
```
暫存器: esp(32bit)、rsp(64bit)

ebp代表框架暫存器(定位點)，很多函數執行完要退回去都可以用這個定位

使用上面的sp去跑位置，讓程式碼運行

![image](https://user-images.githubusercontent.com/79677914/174251933-7a481252-d9b7-45bc-bc2d-f446e187806c.png)
* foobar.c
```
#include <stdio.h>

int foobar(int a, int b, int c)
{
    int xx = a + 2;
    int yy = b + 3;
    int zz = c + 4;
    int sum = xx + yy + zz;

    return xx * yy * zz + sum;
}

int main()
{
    int r = foobar(77, 88, 99);
    printf("r=%d\n", r);
}
```