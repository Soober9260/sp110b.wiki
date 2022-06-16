## C 常錯寫法(圖出自老師教材中)
![](https://user-images.githubusercontent.com/79677914/174163005-75d865c2-d48d-45c3-8864-56e0443950c9.png)
![](https://user-images.githubusercontent.com/81726807/173250217-b162f8b9-568f-4265-91d8-054ca3eaad29.png)

***
## 動態分配空間
```
malloc()  // 用來分配動態矩陣，用多了速度會變慢
   
// 寫C盡量靜態化，才不會站內存
    
// 使用malloc後，後面一定要加上free
    
double a[5] = {1};

// malloc(sizeof(a) * sizeof(double)) ??
double *c = malloc(sizeof(a));  // ??? c[4]?  // 設定動態容器大小

// malloc 失敗要進行錯誤處理
if (c==NULL) {printf("malloc fail"); exit(1);}
//.....
free(c);

// malloc 出現 就要出現 free，不然會一直卡記憶體
```