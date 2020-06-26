## 找不到dx
在build.gradle 添加.bat后缀
```
def dxUtilPath = "${sdkDirectory.path}/build-tools/${buildToolsVersion}/dx.bat"
```
## 找不到jre
在build.gradle 的findJavaHome()里面手动修改本地的Java路径
## JNI编译
> 在Telegram\TMessagesProj\jni\Android.mk文件中添加：
```
LOCAL_SHORT_COMMANDS := true
```
> 在Telegram\TMessagesProj\jni\Application.mk文件中添加：
```
APP_SHORT_COMMANDS := true
```

## 参考链接
[在Windows上编译Android Telegram（2019最新）](https://jimbray.xyz/post/build-telegram-on-windows/)

---
> 这篇有点小问题,
```
jni/Application.mk首行应该添加
APP_SHORT_COMMANDS := true
```
[android studio3.6.2编译 Telegram客户端6.0.1（1911）版本](https://blog.csdn.net/robinfoxnan/article/details/105229067)

---
[在Android Studio上编译自己的Telegram](https://www.jianshu.com/p/8746c3378e3b)