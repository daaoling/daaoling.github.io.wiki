IOS 真机调试

* 登陆开发者主页,申请开发者账号
* Create Certificate : 让电脑具备真机调试的功能
* Create App ID
* 注册真机设备
* Create MobileProvision 

但是如果要团队共享，则需要导出 p12 文件

[2015年最新苹果开发者账号注册流程详解](http://www.niaogebiji.com/article-5703-1.html)

[iOS申请证书，Certificates, Identifiers &Profiles 简介](http://my.oschina.net/u/1245365/blog/196263)

[原	ios申请真机调试( xcode 5)详细解析](http://my.oschina.net/u/1245365/blog/196420)

[理解Certificate、AppId和Provisioning Profile](http://www.finalshares.com/read-545)

我们申请一个Certificate之前，需要先申请一个Certificate Signing Request (CSR) 文件，

而这个过程中实际上是生成了一对公钥和私钥，保存在你Mac的Keychain中。

代码签名正是使用这种基于非对称秘钥的加密方式，用私钥进行签名，用公钥进行验证。

https://github.com/leecade/ios-dev-flow
