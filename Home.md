## 参数配置

如果要获取数据，需要配置3个参数，分别是：

* `phone`：账号
* `password`：密码
* `deviceId`：设备ID（通过抓包可得）

## 可用性

可用性暂未测试，理论上在所有学校都能使用

## 以下是编写过程中的启发

### 抓包

分析登录：获取了两个包`https:\/\/compus.xiaofubao.com\/login\/getPublicKey`和`https:\/\/compus.xiaofubao.com\/login\/doLoginByPwd`，通过查看包的内容分析可知后面包参数中的密码通过前一个包提供的公钥（publikey）RSA加密得到。于是尝试使用正确的密码通过在线RSA加密发送doLoginByPwd请求，发现返回结果提示用户名或密码不正确。说明RSA解密肯定是对了，可能是加密的时候添加了某些字符串或者是又加密了一层。于是下载了易校园APP通过压缩包解压，发现\assets\apps\H53A74C8B\www\ui\login\login.html的网页源码正是登录界面，于是分析网页源码，非常容易发现里面的login.js，通过搜寻找到hex_md5(userPwd)说明密码是先经过了md5编码然后再进行RSA编码。于是通过将密码进行hex_md5然后通过公钥加密，发送doLoginByPwd请求，发现成功返回结果拿到关键参数token、id。

### deviceId

本程序还未能实现全自动化，`deviceId`参数还需要抓包，主要是`deviceId`与之前的`deviceId`不一样会直接提示设备已更换需要验证，然而手上没有模拟器，重新安装APP，发现`deviceId`根本不变，于是找到易校园APP压缩包，发现`deviceId`的定义是匿名设备标识符OAID（不知道用程序怎么获取），暂时只能自己抓包填写。

### IOS抓包软件

用到一款免费没广告抓包软件叫：Stream，在AppStroe就能下载。