## 環境設定
安裝 gcc、MSYS2、WSL(則一)
MSYS2和WSL用window模擬Linux
WSL類似Linux，無法寫視窗
***
### 產生執行檔的過程:

![image](https://user-images.githubusercontent.com/79677914/174156368-951a1a9a-3333-47ee-af89-2b37f78b3aff.png)

***
## 使用GCC執行C
```
gcc hello.c -o hello   # 會編譯成exe檔
./hello   # 執行檔案
# 編譯、主譯、連結，一起做
gcc main.c sum.c -o run   # 使用到兩個c檔案，主程式必須要 #include "sum.h"
# 組合語言和C語言可以一起處理
gcc main.c sum.s -o run
```
## 使用GCC產生組合語言
```
gcc -S hello.c -o hello.s   # 會編譯成組合語言檔

gcc -S main.c -o main.s

# 使用 -c 會把 組合語言 轉成 目的檔(16進位，一種特殊格式) 
gcc -c hello.s -o hello.o   
```
## 使用GDB進行Debug
```
$ gcc -g fact.c -o fact.o   
$ gdb fact.o   # 進入gdb模式
.....
....
(gdb)  	        # 這裡可以輸入命令 r(run; 全部執行) 或是 n(next; 一步一步執行)
		# 可以加上中斷點 b(break)  後面可以加上數字或是文字(斷點位置)
		# 如果要進去其他函式，可以使用 s
		# p: print (p r 會印出r的變量，p x=1 會把 x 設成 1 後再印出)
		# p 是 single assignment 會出現$
		# c(continue): 可以用在p完，讓程式碼繼續走
		# 如果有加上中斷點，可以使用 n(next) 進行下一步
```
 * [ggc 指令](https://gcc.gnu.org/onlinedocs/gcc-11.2.0/gcc/Option-Summary.html#Option-Summary)
