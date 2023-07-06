# 以下是iOS（未越狱）汉化补丁说明：
* 本补丁采用链接重定向原理，如果您的代理软件不支持Url Rewrite或Https解密，可能无法使用本补丁
* 推荐使用Quantumult、QuantumultX、Surge等，Shadowrocket在Https解密部分并不稳定，有小概率无法正常使用
* 如果使用QuantumultX，请确保通过其正版验证，即共享账号下载的QuantumultX将无法使用Url Rewrite和Https解密，Quantumult无此问题
* 配置过程中有疑惑或困难，请查阅本wiki的疑难解答页面
* 以下是Quantumult系列配置教程，较复杂，请耐心看完。其他软件配置过程有所不同，原理类似
---
## 1、生成并配置证书：
### Quantumult X：   
点击MitM下的“生成证书”以生成一个新证书  
再点击“配置证书”，允许下载该证书
### Quantumult：  
进入Https解密，打开开关，点击“生成密钥及证书”，右上角保存，允许下载描述文件
### 
---
## 2、信任证书：
_该证书由代理软件生成，仅用于该汉化补丁，不会获取其他任何数据_  
_以下操作基于iOS 13.4.1，低版本或高版本系统可能存在差异_  
_如果此步骤失败，有可能提示“MitM所需证书未安装，链接已断开”，导致无法正常使用quantumult主要功能_
* 左图：返回桌面，进入系统设置-通用-描述文件（靠下）-刚才下载的证书-右上角安装。直到显示已验证（绿色）
* 右图：之后进入系统设置-通用-关于本机-证书信任设置（最下面）-将刚才的证书勾选信任
* 返回Quantumult系列软件，应显示“证书已安装已信任”  
<img src="https://github.com/game-reverse/IrisMysteria/raw/master/img/3.PNG" width="200">
<img src="https://github.com/game-reverse/IrisMysteria/raw/master/img/4.PNG" width="200">

---
## 3. 添加配置链接
### 注意：如果想要获得全文本的汉化，请使用如下发布页的订阅链接，而非本页给出的链接  
* https://github.com/game-reverse/IrisMysteria-Translate/wiki/iOS汉化补丁配置教程
### Quantumult X（左图）：  
点击右下角图标，启用“重写”和“MitM”，在“重写”的“引用”处填入链接：  
https://raw.githubusercontent.com/game-reverse/IrisMysteria/master/quantumult_X-imys.conf  
_此项操作仅追加配置，不会替换原有配置_  
### Quantumult（右图）：  
设置-编辑配置文件，浏览器打开以下链接，将英文内容复制到配置文件结尾  
https://raw.githubusercontent.com/game-reverse/IrisMysteria/master/quantumult-imys.txt  
<img src="https://github.com/game-reverse/IrisMysteria/raw/master/img/1.PNG" width="200">
<img src="https://github.com/game-reverse/IrisMysteria/raw/master/img/2.PNG" width="200">

### 

---
## 4、测试：
* 先启动quantumult（x），里面必须已经有订阅或节点，如果之前用的shadowrocket（小火箭），请先把订阅链接拷贝至quantumult（x），不启动一定无法通过测试  
* 进入Safari（或其他浏览器），输入  
https://adweimk.cdn.aimia.dmmgames.com/12345678_9/assetbundle/iOS/scenarios/
* 只要链接发生跳转（最终应跳转到rkyfxfex开头的链接）则测试通过，显示网页无法访问是正常现象
* 如果测试未通过，请检查先前操作步骤，重新设置配置文件，或者删除证书重新配置
* 如果测试通过，游戏卡在登陆界面无法进入，请检查quantumult配置，例如是否开启全局或策略模式，而不是直连。或者关闭url重写和https解密，尝试登陆游戏
---
## 5、进入游戏：
* 为保证技能补丁和字体文件正常下载，请打开游戏，不点击开始游戏，左上角第三个清除游戏数据，然后开始游戏重新加载所有数据
---
## 说明：
* 已汉化的章节将显示汉化，未汉化的部分将仍显示原文
* 此补丁不需要一次性下载所有图片数据
* 如果第4步测试通过，游戏内加载资源失败，请清除第一步新增的配置，并重复第一步
* 本文档或汉化补丁会不定期更新
* 如有任何问题，或提供其他软件的教程，请提出issue，或者加qq：971921596，须注明iOS补丁求助