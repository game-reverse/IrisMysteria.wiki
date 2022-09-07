# 流星ワールドアクター The Strange World页游完全解包

最后更新时间：2022.08.12

由于游戏将于2022.09.12关服，如无新内容更新，本项目将为最完全版  

## 一、包含内容

*   已将不同类型文件分类打包，按需下载即可
*   MeteorAllAssetBundles：所有资源的未解包UnityFS格式（注意是未解包），一般不需要下载，想要自己解包的可以下载，本次包含了所有语音包
*   Image：包含背景、剧情CG、活动Banner、战场背景、HCG等
*   TatiSpine：包含所有角色立绘，使用spine模型，配置文件是skel格式，版本号3.6.53，使用方法见下
*   Text：所有剧情文本（xml格式和json格式）
*   Sound：包含BGM、战斗语音、主界面语音、剧情语音（剧情语音和Text原本位于同一文件夹）
*   Other：不便分类的其他文件，例如技能效果、图标、抽卡图片等

## 二、下载地址：

*   解压密码和提取码都是Meteor
*   所有rar均已打3%恢复记录，如有损坏请先自行尝试修复

### 1、OneDrive世纪互联（国内服务器速度很快，不必挂代理）

https://panvvip-my.sharepoint.cn/:f:/g/personal/vip20_panvvip_partner_onmschina_cn/Eg1gtpuGwZBCvpNriObSA9MBSI7wN1-neTku_pKTqg11Sg?email=receive_code%40protonmail.com&e=gBQJZC  

打开后点击发送验证码，随后打开新标签页输入https://mail.protonmail.com/login  
并用以下公用账户登录，理论上不需要二次验证  
账户名：receive_code  
密码：abc123456  
登陆后检查最新邮件（或者垃圾邮件），将验证码填入OneDrive页面里，即可访问与下载  

### 2、OneDrive for Business（国外，国内下载可能需要代理）
https://greenjerry-my.sharepoint.com/:f:/g/personal/admin_greenjerry_onmicrosoft_com/EpQW5Mq_5QBMvy7eZKa6WjkBqngSg4qrQPIqkz4f8hQ-Cg?e=bretcU   
访问密码Meteor  

### 3、OneDrive 个人版（国外，国内下载可能需要代理）
https://1drv.ms/u/s!AtA7mQ1TlNg4hyhYkjegjFARAYQo?e=AcGQBB   
访问密码Meteor  

## 三、模型用法说明：

### 1、Spine用法

*   Spine模型所需文件是model目录里的无拓展名文件（实际为json格式），.atlas文件和.png贴图
*   加载模型的方式1（强烈推荐）：使用一个开源项目[Hime-Display](https://github.com/TSKI433/hime-display)，不仅支持spine，而且支持live2d、MMD、VRoid，功能非常齐全  
*   加载模型的方式2：使用Live2dViewerEX搭配上DLC（Spine支持），可以在Steam购买，建议支持正版
*   加载模型的方式3：使用Spine官方编辑器，试用版由于不能自由调节安装版本，不确定能否成功加载，建议支持正版
*   加载模型的方式4：使用Unity搭配Spine的SDK导入模型（根据SDK的使用协议，只有购买了Spine编辑器的才可使用，建议支持正版）
*   此外还有Skeleton viewer等工具，未测试
