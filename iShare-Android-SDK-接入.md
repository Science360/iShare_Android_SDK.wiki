# 版本信息
* 版本号	   V0.1
* 日期       2018/1/16
* 跟新内容    初始化内容


# 一 引言
## 1.  编写目的
本文档是游戏厂商接入iShare 的操作步骤和技术指南。

## 2.  定义	
* iShare工具:    iShare 帮助手机APP，手机游戏方便社交病毒传播的工具
* SDK:          手机APP 或 游戏接入iShare SDK 后就可以进行社交推广。目前只支持 Android 手机
* CP平台:        游戏厂商在需要先在CP平台里面注册需要推广的游戏，然后再接入SDK。

# 二 平台简绍
  请访问官网 http://www.ishare010.com

# 三 接入流程
      1 CP 账号注册  ==>  2 社交平台注册  ==> 3 SDK 接入 ==> 4 建立游戏，上传游戏包和签名
      5 游戏审核  ==>6 游戏上线

## 1 CP 账号注册 
通过 iShare 的CP平台注册一个账号(http://cp.ishare010.com)，注册之后 iShare 运营人员，会根据注册者注册信息，主动联系您。请在运营人员的引导下完成剩余公司相关信息录入。

## 2 社交平台注册
iShare 激励玩家的分享，这些分享是通过 微信，QQ 以及新浪微博完成。iShare SDK 要能顺利完成这些平台的分享，需要到各自平台注册APP，获取APP ID，并在 iShare SDK 接入时把这些信息告知SDK。

### 微信开放平台
**平台地址** https://open.weixin.qq.com
**注意事项**
* 获取签名时，一定要用正式得签名的游戏包
* 微信审核周期为 7 天，需要审核通过后才能获取APP ID

### QQ 开放平台
**平台地址** http://open.qq.com/
**注意事项**
* QQ 开放平台只要创建应用就有APP ID, 不用完善资料和审核。
* QQ 开放平台是一个渠道，如果完善资料和提交审核，上线后会在腾讯应用商店出现。

### 新浪微博开放平台	
**平台地址** http://open.weibo.com/
**注意事项**
* 获取签名时，一定要用正式得签名的游戏包
* 新浪开放平台创建APP并完善资料后，就有APP ID，并且能够分享。
* 新浪微博开放平台APP 需要提交新浪审核，不然用户在分享时，显示的是来自未审核应用。
* 新浪微博开放平台APP审核通过后，如果上线，将会在新浪的应用中心出现。



## 3 SDK接入
* iShare Lib  包引入
   从GitHub 下载 iShare Lib 包 （[SDK 地址](https://github.com/Science360/iShare_Android_SDK)），将压缩包中的 jar 包解压到游戏工程的 libs 目录下。

* 在AndroidManifest.xml 中添加以下权限

      `...
       <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
       <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
       <uses-permission android:name="android.permission.INTERNET" />
       <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
       <uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
       ...`

3）接入SDK

  玩家登录，玩家消费，个人中心，分享

4 建立游戏，上传游戏包和签名
