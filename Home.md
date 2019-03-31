# android启动模式（xml形式、java形式）
## xml形式
### 1. Standard 标准模式
   说明： Android创建Activity时的默认模式，假设没有为Activity设置启动模式的话，默觉得标准模式。每次启动一个Activity都会又一次创建一个新的实例入栈，无论这个实例是否存在。
### 2. SingleTop 栈顶复用模式
分两种处理情况：
* 须要创建的Activity已经处于栈顶时，此时会**直接复用栈顶的Activity**。不会再创建新的Activity；
```
A->B->C->C(C为singleTop)**
03-29 10:49:42.665 4993-4993/com.gpc.bootmodetest D/------MainActivity: onCreate: 
03-29 10:49:45.435 4993-4993/com.gpc.bootmodetest D/-----AActivity: onCreate: 
03-29 10:49:46.265 4993-4993/com.gpc.bootmodetest D/----BActivity: onCreate: 
03-29 10:49:47.357 4993-4993/com.gpc.bootmodetest D/----CActivity: onCreate: 
03-29 10:49:48.282 4993-4993/com.gpc.bootmodetest D/----CActivity: onNewIntent: (C->C复用旧页面)
点击返回
03-29 10:49:55.425 4993-4993/com.gpc.bootmodetest D/----CActivity: onDestroy: 
03-29 10:49:58.692 4993-4993/com.gpc.bootmodetest D/----BActivity: onDestroy: 
03-29 10:49:59.609 4993-4993/com.gpc.bootmodetest D/-----AActivity: onDestroy: 
```
* 若须要创建的Activity不处于栈顶，此时会又一次创建一个新的Activity入栈，_**同Standard模式一样**_。
```
A->B->C->A(A为singleTop)
03-29 10:46:59.697 4993-4993/com.gpc.bootmodetest D/------MainActivity: onCreate: 
03-29 10:47:28.036 4993-4993/com.gpc.bootmodetest D/-----AActivity: onCreate: 
03-29 10:47:30.652 4993-4993/com.gpc.bootmodetest D/----BActivity: onCreate: 
03-29 10:47:31.794 4993-4993/com.gpc.bootmodetest D/----CActivity: onCreate: 
03-29 10:47:34.125 4993-4993/com.gpc.bootmodetest D/-----AActivity: onCreate: (C->A重新生成一个A页面)
点击返回
03-29 10:48:06.814 4993-4993/com.gpc.bootmodetest D/-----AActivity: onDestroy: 
03-29 10:48:09.377 4993-4993/com.gpc.bootmodetest D/----CActivity: onDestroy: 
03-29 10:48:12.440 4993-4993/com.gpc.bootmodetest D/----BActivity: onDestroy: 
03-29 10:48:38.361 4993-4993/com.gpc.bootmodetest D/-----AActivity: onDestroy:
```