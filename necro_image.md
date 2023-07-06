# 凍京NECRO SUICIDE MISSION完全解包

最后更新时间：2022.06.29，更新了一点点内容  

由于游戏将于2022.06.30关服，如无新内容更新，本项目将为最完全版  

あいりすミスティリア！图片资源提取：https://github.com/game-reverse/IrisMysteria/wiki/Images

## 一、包含内容

*   已将不同类型文件分类打包，按需下载即可
*   AllAssetBundles：除角色语音外所有资源的未解包UnityFS格式（注意是未解包），一般不需要下载，想要自己解包的可以下载
*   BattleModelSpine：包含所有战斗场面敌我双方的战斗模型，使用spine模型，配置文件是json格式，版本号直接可读，使用方法见下
*   Bgimage：所有背景图
*   BGM：包含BGM和部分SE
*   HSImage-original：静态HCG图片，原始文件就是扁的（2048*1024），应该是游戏运行时根据屏幕尺寸拉伸到正常尺寸，实际尺寸大约是1536*1024
*   HSImage-fixed：静态HCG图片，已拉伸成1536*1024尺寸
*   live2d：live2d模型，使用方法见下
*   masterdata：所有的游戏参数，内包含直接可读的json格式，加密的文件，以及未解包的UnityFS格式文件，三种类型内容相同，除json格式以外其他两种格式供自行尝试解密。共4.3w碎文件请注意
*   Movie：所有HS的视频，格式是webm，不包含音轨，音轨应该在sound中
*   OtherImage：包括活动介绍图、抽卡页面介绍图、登录奖励图等
*   sound：包含所有角色语音包，m4a格式，共13GB 10w文件
*   Text：所有剧情文本，包含日文和台服繁中

## 二、下载地址：

*   解压密码和提取码都是necroSM
*   所有rar均已打3%恢复记录，如有损坏请先自行尝试修复

### 1、OneDrive世纪互联（国内服务器速度很快，不必挂代理）

https://panvvip-my.sharepoint.cn/:f:/g/personal/vip20_panvvip_partner_onmschina_cn/Ei8wtNm6UpdPuYYKDU5Ub3sBwqYSx9FVNiy57L-TynlEwA?email=receive_code%40protonmail.com&e=JUShmj

打开后点击发送验证码，随后打开新标签页输入https://mail.protonmail.com/login  
并用以下公用账户登录，理论上不需要二次验证  
账户名：receive_code  
密码：abc123456  
登陆后检查最新邮件（或者垃圾邮件），将验证码填入OneDrive页面里，即可访问与下载  

### 2、OneDrive for Business（国外，国内下载可能需要代理）

https://greenjerry-my.sharepoint.com/:f:/g/personal/admin_greenjerry_onmicrosoft_com/EjngACmIQuBAjQxW6EsgSPwBMZRW6nEtsyTlGVM8uZWA-g?e=JaE1IP  
访问密码necroSM

### 3、OneDrive 个人版（国外，国内下载可能需要代理）

https://1drv.ms/u/s!AtA7mQ1TlNg4hGCFV2CXZO6EZKv-?e=XUxkhf  
访问密码necroSM

## 三、模型用法说明：

### 1、Spine用法

*   Spine模型所需文件是model目录里的无拓展名文件（实际为json格式），.atlas文件和.png贴图
*   加载模型的方式1（强烈推荐）：使用一个开源项目[Hime-Display](https://github.com/TSKI433/hime-display)，不仅支持spine，而且支持live2d、MMD、VRoid，功能非常齐全  
*   加载模型的方式2：使用Live2dViewerEX搭配上DLC（Spine支持），可以在Steam购买，建议支持正版
*   加载模型的方式3：使用Spine官方编辑器，试用版由于不能自由调节安装版本，不确定能否成功加载，建议支持正版
*   加载模型的方式4：使用Unity搭配Spine的SDK导入模型（根据SDK的使用协议，只有购买了Spine编辑器的才可使用，建议支持正版）
*   此外还有Skeleton viewer等工具，未测试

### 2、live2d用法

*   加载的方法众多，例如可以使用官方的查看器（功能较少且软件逻辑混乱，不推荐）或者Live2dViewerEX（功耗相对较大，对电脑配置要求可能较高）
*   这里推荐一个Github开源项目[Hime-Display](https://github.com/TSKI433/hime-display)，实现了类似Live2dViewerEX的功能，且在Windows平台上占用较低，且同时支持moc3和moc模型，经测试完美支持本作所有live2d模型

## 四、解包和爬虫的方法

*   **仅供学习交流使用，游戏文件版权归官方运行团队所有，请不要使用任何下载的资源进行二次开发，避免侵权**

*   仅提供思路，不提供源码，思路以伪代码形式呈现

### 1、链接

```
1、host列表：
https://cdn-r18.necro-sm.dmmgames.com/files/manifest/webgl/r18/manifest.json
2、master.dmm列表
https://cdn-r18.necro-sm.dmmgames.com/files/manifest/webgl/r18/master.json
3、所有AssetBundle非声音资源列表：
https://cdn-r18.necro-sm.dmmgames.com/files/manifest/webgl/r18/assetbundle.json
4、声音资源列表：
https://cdn-r18.necro-sm.dmmgames.com/files/manifest/webgl/r18/advvoice.json
=============================================================================
HOST:
https://cdn-r18.necro-sm.dmmgames.com

HSMovie_webm:
/secure/data/webgl/resources/movie/<b64str>.webm

HSImage:
/secure/data/webgl/resources/notinit/advchara_r18/har_00030_image.dmm
或
/secure/data/webgl/resources/image_unit_harem_r18/harem_00029.dmm

live2d:
/secure/data/webgl/resources/notinit/live2d/l2d00210.dmm
/secure/data/webgl/resources/notinit/live2d/l2d00210a.dmm
```

### 2、常规资源下载

```python
AppKey = "B3u5C3Y6kqw5jfUwH4SurNcjXV44rHyr"
url_body = "/secure/data/webgl/resources/xxx/xxx/xxx.xxx"
s=base64.urlsafe_b64encode(byte[] md5(concat(AppKey,url_body,unixtimestamp)))
t=unixtimestamp()

Example:
url_body = "/secure/data/webgl/resources/master.dmm"
s=base64.b64encode(byte[] md5('B3u5C3Y6kqw5jfUwH4SurNcjXV44rHyr/secure/data/webgl/resources/master.dmm1589461200'))
t=1589461200

https://cdn-r18.necro-sm.dmmgames.com/secure/data/webgl/resources/master.dmm?s=l8HXp54P0MrRdnvRo7rTnQ&t=1589461200&h=f3674dc7fa655a7666192851406abf47
```

### 3、Movie下载

```python
MediaResourceKey = "mediaresourcekey"
b64str=base64.b64encode(md5(original_name+'mediaresourcekey').digest()).decode('utf-8')
b64str=b64str.replace('+','_').replace('=','_').replace('/','_')
然后参考上面常规资源下载的方法，将b64str作为文件名传入
```

### 4、masterdata解密（需要先解包UnityFS得到加密txt）

```python
key = byte[] md5('DMM.OLG.Unity.Engine.MasterLoader')
decrypt_data = TripleDES.decrypt(base64decode(data), key, MODE_ECB)
json_data = zlib.decompress_raw_deflate(base64decode(decrypt_data))
```