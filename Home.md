# android启动模式（xml形式、java形式）
## xml形式
### 1. Standard 标准模式
   说明： Android创建Activity时的默认模式，假设没有为Activity设置启动模式的话，默觉得标准模式。每次启动一个Activity都会又一次创建一个新的实例入栈，无论这个实例是否存在。
### 2. SingleTop 栈顶复用模式
分两种处理情况：
* 须要创建的Activity已经处于栈顶时，此时会**直接复用栈顶的Activity**。不会再创建新的Activity；
> **A->B->C->C(C为singleTop)**
```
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
> **A->B->C->A(A为singleTop)**
```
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
### 3. SingleTask 栈内复用模式
说明：若须要创建的Activity已经处于栈中时，此时不会创建新的Activity，而是将存在栈中的Activity上面的其他Activity所有销毁，使它成为栈顶。
> **A->B->C->A(A为singleTask)**
```
03-29 11:01:57.496 6708-6708/? D/------MainActivity: onCreate: 
03-29 11:02:02.736 6708-6708/com.gpc.bootmodetest D/-----AActivity: onCreate: 
03-29 11:02:03.519 6708-6708/com.gpc.bootmodetest D/----BActivity: onCreate: 
03-29 11:02:04.302 6708-6708/com.gpc.bootmodetest D/----CActivity: onCreate: 
03-29 11:02:04.996 6708-6708/com.gpc.bootmodetest D/----BActivity: onDestroy: 
03-29 11:02:05.014 6708-6708/com.gpc.bootmodetest D/-----AActivity: onNewIntent: 
03-29 11:02:05.343 6708-6708/com.gpc.bootmodetest D/----CActivity: onDestroy:  (C->A  先结束B，复用旧A，结束C)
返回
03-29 11:02:07.011 6708-6708/com.gpc.bootmodetest D/-----AActivity: onDestroy: 
03-29 11:02:08.280 6708-6708/com.gpc.bootmodetest D/------MainActivity: onDestroy: 
```
> **A->B->C->C(C为singleTask)**
```
03-29 11:03:24.287 6708-6708/com.gpc.bootmodetest D/------MainActivity: onCreate: 
03-29 11:03:25.595 6708-6708/com.gpc.bootmodetest D/-----AActivity: onCreate: 
03-29 11:03:26.316 6708-6708/com.gpc.bootmodetest D/----BActivity: onCreate: 
03-29 11:03:27.028 6708-6708/com.gpc.bootmodetest D/----CActivity: onCreate: 
03-29 11:03:28.524 6708-6708/com.gpc.bootmodetest D/----CActivity: onNewIntent: (C->C复用旧页面)
返回
03-29 11:03:30.863 6708-6708/com.gpc.bootmodetest D/----CActivity: onDestroy: 
03-29 11:03:32.261 6708-6708/com.gpc.bootmodetest D/----BActivity: onDestroy: 
03-29 11:03:34.263 6708-6708/com.gpc.bootmodetest D/-----AActivity: onDestroy: 
03-29 11:03:38.745 6708-6708/com.gpc.bootmodetest D/------MainActivity: onDestroy: 
```
### 4. SingleInstance 单实例模式
说明： SingleInstance比較特殊，是全局单例模式，是一种加强的SingleTask模式。它除了具有它所有特性外，还加强了一点：具有此模式的Activity仅仅能单独位于一个任务栈中。
> **A->B->C->A(A为singleInstance)**
```
03-29 10:54:02.033 5854-5854/? D/------MainActivity: onCreate: 
03-29 10:55:58.397 5854-5854/com.gpc.bootmodetest D/-----AActivity: onCreate: 
03-29 10:56:00.569 5854-5854/com.gpc.bootmodetest D/----BActivity: onCreate: 
03-29 10:56:02.549 5854-5854/com.gpc.bootmodetest D/----CActivity: onCreate: 
03-29 10:56:06.449 5854-5854/com.gpc.bootmodetest D/-----AActivity: onNewIntent: (C->A复用A页面)
点击返回
03-29 10:56:09.111 5854-5854/com.gpc.bootmodetest D/-----AActivity: onDestroy: 
03-29 10:56:10.607 5854-5854/com.gpc.bootmodetest D/----CActivity: onDestroy: 
03-29 10:56:11.460 5854-5854/com.gpc.bootmodetest D/----BActivity: onDestroy: 
03-29 10:56:12.581 5854-5854/com.gpc.bootmodetest D/------MainActivity: onDestroy: 
```
> **A->B->C->C(C为singleInstance)**
```
03-29 10:57:40.767 6227-6227/com.gpc.bootmodetest D/------MainActivity: onCreate: 
03-29 10:58:08.976 6227-6227/com.gpc.bootmodetest D/-----AActivity: onCreate: 
03-29 10:58:10.504 6227-6227/com.gpc.bootmodetest D/----BActivity: onCreate: 
03-29 10:58:12.057 6227-6227/com.gpc.bootmodetest D/----CActivity: onCreate: 
03-29 10:58:13.364 6227-6227/com.gpc.bootmodetest D/----CActivity: onNewIntent: (C->C复用旧页面)
点击返回
03-29 10:58:17.226 6227-6227/com.gpc.bootmodetest D/----CActivity: onDestroy: 
03-29 10:58:18.410 6227-6227/com.gpc.bootmodetest D/----BActivity: onDestroy: 
03-29 10:58:20.090 6227-6227/com.gpc.bootmodetest D/------MainActivity: onDestroy: 
03-29 10:58:21.553 6227-6227/com.gpc.bootmodetest D/-----AActivity: onDestroy:
```

## java形式：通过Intent的addFlags方法去动态指定一个启动模式
