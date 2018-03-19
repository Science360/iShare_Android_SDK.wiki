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

### QQ 开放平台 (需要企业营业执照)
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

* 接入SDK

    `ShareRequest SR = new ShareRequest(this.getApplicationContext());  // 初始化iShare 对象`

    `SR.setCallBack(this);  // 设置callback 调用接口，需要实现接口“HttpInterfaceUitl”。该回掉可以不用实现`
    
    `// 注册iShare 对象`

    `// playerAccount 玩家在游戏中的唯一账号标识 （必须）`

    `// gameZone  玩家所在游戏区信息  （可填）`

    `// playerPhoneNumber 玩家电话号码  (可填)`

    `// wetchatAppId 微信开放平台APP ID （必须）`

    `// QQAppId QQ 开放平台APP ID （必须）`

    `// SinaWeiboAppid  新浪微博 APP ID （必须）`


    `SR.regist(playerAccount,gameZone,playerPhoneNumber,wetchatAppId,QQAppId,SinaWeiboAppid  );`

    
    `// 玩家角色信息，玩家创建角色时调用，角色信息会在玩家个人页面显示`

    `SR.addrole(nickname,occupation,gameremark,rolecode,rolelevel)`

    `//  @param nickname 游戏角色昵称`

    `//  @param occupation 游戏角色职业`

    `//  @param gameremark 备注信息`

    `//  @param rolecode 角色编码`

    `//	 @param rolelevel 游戏角色等级`

     
    `// 玩家有充值行为时，调用该接口，告诉iShare 平台，完成充值信息记录，和返利计算`    

    `SR.rechangeMoney(cash);`

    `// 当玩家点击游戏中的分享，返利信息时调用该接口，启动iShare 分享，返利个人界面。`

   `SR.playercenter()`

### 4 建立游戏，上传游戏包和签名
    请移步到 CP 平台，按平台需求上传游戏内容。 Http://cp.ishare010.com

