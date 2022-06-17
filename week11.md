## race condition

使用公用變數就會發生這種問題
```
#include <stdio.h>
#include <pthread.h>

#define LOOPS 100000000
int counter = 0;

void *inc()
{
  for (int i=0; i<LOOPS; i++) {
    counter = counter + 1;
  }
  return NULL;
}

void *dec()
{
  for (int i=0; i<LOOPS; i++) {
    counter = counter - 1;
  }
  return NULL;
}


int main() 
{
  pthread_t thread1, thread2;

  pthread_create(&thread1, NULL, inc, NULL);
  pthread_create(&thread2, NULL, dec, NULL);

  pthread_join( thread1, NULL);
  pthread_join( thread2, NULL);
  printf("counter=%d\n", counter); // 出來的結果不會是0，會在1億和-1億之間
  // 因為組合語言的關係，在程序互相交錯時，裡面的值就會錯亂
    /*
    	R1 = C
    	R1 = R1 + 1
    	C = R1
    */
    /*
    	R1 = C
    	R1 = R1 -1
    	C = R1
    */
}

```
需要使用
```
#include <stdio.h>
#include <pthread.h>

pthread_mutex_t mutex1 = PTHREAD_MUTEX_INITIALIZER;
#define LOOPS 100000
int counter = 0;

void *inc()
{
  for (int i=0; i<LOOPS; i++) {
    pthread_mutex_lock( &mutex1 );  // 採用互斥鎖的鎖定方式
    counter = counter + 1;
    pthread_mutex_unlock( &mutex1 );
  }
  return NULL;
}

void *dec()
{
  for (int i=0; i<LOOPS; i++) {
    pthread_mutex_lock( &mutex1 );
    counter = counter - 1;
    pthread_mutex_unlock( &mutex1 );
  }
  return NULL;
}


int main() 
{
	pthread_t thread1, thread2;

	pthread_create(&thread1, NULL, inc, NULL);
  pthread_create(&thread2, NULL, dec, NULL);

  pthread_join( thread1, NULL);
  pthread_join( thread2, NULL);
  printf("counter=%d\n", counter);  // 執行幾次都是 0
}
```

## fork

> fork函數可以讓一個應用程式產生很多行程(process)，他有傳回值，假如return == 0 代表是新產生的process

### posix
* 可移植作業系統介面(Portable Operating System Interface of UNIX，縮寫為 POSIX )，是一種標準
### process

行程，代表一個程式可以運行多次，執行一次多一個行程(有的也會出現多個行程)，行程大多運行在背景，使用```ps```可以查看process

```
#include <stdio.h> 
#include <sys/types.h> 
#include <unistd.h>  // 在linux環境下才可以引入

int main() { 
    printf("%-5d : enter\n", getpid());  // getpid() 可以查看thread進行狀況
	/* 還沒有fork()，只有一個process
4100  : enter
    */
    fork(); // 使用unistd.h，一個行程分叉成父子兩個行程
    printf("%-5d : after 1st fork\n", getpid());
	/* fork()一次，兩個個process 
4100  : after 1st fork
4101  : after 1st fork
	*/
    fork(); // 兩個行程又分別分叉出兩對父子，所以變成四個行程。
    printf("%-5d : Hello world!\n", getpid());
    /* fork()兩次，四個process 
4100  : Hello world!
4102  : Hello world!
4101  : Hello world!
4103  : Hello world!
	*/
}
```
## 多工處裡

### exec

process的切換
有exec這種字的，都會切換到其他的執行碼，下面的內容就不會執行了
```
#include <stdio.h>
#include <unistd.h>

int main() {
  char *arg[] = {"ls", "-l", NULL };
  printf("execvp():before\n");
  execvp(arg[0], arg);  // 使用unistd.h，可以把這個 process 換成上面的指令 ls
  printf("execvp():after\n");  // 這行不會執行
}
```
### system

* mysystem1.c
```
#include <stdio.h>
#include <unistd.h>
#include <sys/types.h> 
#include <sys/wait.h>

int mysystem(char *arg[]) {
  if (fork()==0) {  // let child process exec ls -l, parent keep going
    execvp(arg[0], arg); // child : exec("ls -l")
  }
  int status;
  wait(&status); // wait通常搭配fork來用，讓fork執行完才retrun
  return status;
}

int main() {
  char *arg[] = {"ls", "-l", NULL };
  mysystem(arg);
  printf("main end!\n");
}

```
* system1.c
```
#include <stdio.h>
#include <stdlib.h>

int main() {
  system("ls -l");  // c的原生函數，可以呼叫指令，不會結束到原生函數
  printf("main end!\n");
}
```
## zombie
如果可以遠端讓別人的電腦使用fork指令，就會讓電腦爆炸(殭屍炸彈)
```
#include <stdlib.h>
#include <sys/types.h>
#include <unistd.h>
int main () {
  pid_t child_pid;
  /* Create a child process. */
  child_pid = fork ();  // 創造進程讓電腦產生垃圾
  if (child_pid > 0) {
    /* This is the parent process. Sleep for a minute. */
    sleep (60);
  } else {
    /* This is the child process. Exit immediately. */
    exit (0);  // child pocess become zombie
  }
  return 0;
}

```
使用fork()和execvp()可以做出shell、bash....