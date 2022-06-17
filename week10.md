* [參考資料](https://github.com/ccc-c/minilisp)

## 函數式編成

```
//?代表true的時候觸發，:代表false的時候觸發
return a == 1 ? a : b   // (a == 1)(true)的時候會回傳a，其他情況回傳b
return a ? a : b  // a != 0 的時候會回傳a，其他情況回傳b  // a == 0 為 false

return a ? a : b ? b : a 
可以寫成下面的這樣
return a ? a        
         : b ? b 
         : a 
if(a!=0){
	return a
}
else{
	if(b!=0) return b
	return a
}
```
不動點 -> 有一個函式至少有一個點能讓 f(x) = x，會有三種結果，發散、聚合、震盪
***
## pair

```
function pair(x, y) {
    return m => m(x, y);
    // return function(m) { return m(x,y);}
}

function head(z) {
    return z((p, q) => p);
    // return z(function(p, q) {return p;})
}

function tail(z) {
    return z((p, q) => q);
}

```
list = pair(1, pair(2, pair(3, pair(4 , null))))
***

## map

使用map(對所有東西都做一個函數)再reduce是大數據分析很常用的方法
```
const one_through_four = list(1, 2, 3, 4);
function map(fun, items) {
    return is_null(items)
    ? null
    : pair(fun(head(items)), map(fun, tail(items)));
}
var ten = map((x)=>x*10, one_through_four)
list_print(ten)  // 10, 20, 30, 40
```
***

## lisp
參數使用:
> 下載wsl使用minilisp來執行test.sh裡面的指令，https://github.com/ccc-c/minilisp

```
('a)  ## 傳回 a
(+ 1 2)  ## 傳回 3
(- 3 5 7)  ## 傳回 -9


(cons 'a 'b)  ## 定義a是頭b是尾，像是pair的用法
(cons 'a (cons 'b (cons 'c ())))
(car '(a b c))  ## 取頭，可以得到a
(cdr '(a b c))  ## 取尾，可以得到(b c)

(eq 'foo 'foo)  ## 判斷使否相等，傳回t或是f

(gensym)   ##會自己生成一個變數 gensym G__0 

((lambda (x) (+ x x x)) 3)   ## 3傳入到前面的x，裡面的3x是回傳值
```