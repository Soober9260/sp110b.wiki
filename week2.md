* **[圖片來源](https://www.slideshare.net/ccckmit/2-73472886)**
## C 常錯寫法
![](https://user-images.githubusercontent.com/79677914/174163005-75d865c2-d48d-45c3-8864-56e0443950c9.png)
![](https://user-images.githubusercontent.com/81726807/173250217-b162f8b9-568f-4265-91d8-054ca3eaad29.png)

***
## 動態分配空間
```
malloc()  # 用來分配動態矩陣，用多了速度會變慢，使用malloc後，後面一定要加上free
   
double a[5] = {1};

# malloc(sizeof(a) * sizeof(double)) ??
double *c = malloc(sizeof(a));  # ??? c[4]?  # 設定動態容器大小

# malloc 失敗要進行錯誤處理
if (c==NULL) {printf("malloc fail"); exit(1);}
#.....
free(c);

```
# CPU0
## 處理器
* **[圖片來源](https://www.slideshare.net/ccckmit/2-73472886)**

架構圖
![image](https://user-images.githubusercontent.com/79677914/174167921-ab970b72-5bb5-40e4-9af0-9328c0d12677.png)
## 暫存器
 * 有16個暫存器
 * R0是唯獨的，永遠都是0，這樣的好處是可以下降指令數量(像是Mov可以使用Add完成)
 * R15是程式計數器(Program Counter)，紀錄目前執行到哪個指令
 * R14是連結暫存器(Link Register)，當呼叫副程式(CALL)，PC會放一份在LR，在切回到主程式時(RET)，再把LR放到PC
 * R13是堆疊指標(Stack Pointer Register)，push、pop指令就會把 SP+1或-1，移動堆疊最頂端
 * R12是狀態暫存器(Status Word)，有兩個位元，用來存是不是0 (zr) 和是不是負的 (ng)
 * 其他的都是通用暫存器

CPU0結構 = ALU +暫存器 + 控制單元 (所有處理器都有的基本元件)

## 指令集
分為四類
* 載入儲存: LD, ST, LDB, ...
* 運算指令: ADD, SUB, XOR, SHL, ROL, ...，
* 跳躍指令: JMP, JGT, JGE, ...，
* 堆疊指令: PUSH, POP, ... 
## 指令格式
* A型的C只能表示 +2048 ~ -2047，暫存器有3個
* L型的C可以表示 +32768 ~ -32767，暫存器有2個
* J型的C可以表示 +(2^23) ~ -(2^23-1)，沒有暫存器
![image](https://user-images.githubusercontent.com/79677914/174169463-004ae5c8-4615-4e40-acbf-f021e7947791.png)
