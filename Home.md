# 科学上网
科学上网，和美国网友谈笑风生。使用时要遵守当地法津法规, 了解防火长城有着维护国家安全的使命。
### 科学上网最简单有效的方案：Hosts + Shadowsocks
1. Hosts 能够解决大部分的科学上网情形，包括Google，U2B在内的世界知名网站，一键点击"Hosts更新"即可，简单快速，不再需要其他任何操作。	 	 
1. Shadowsocks 则可以解决Hosts之外的科学上网情形，点击即可自动获取免费SS帐号（特别感谢<a href="http://weibo.com/5266203056" target="_blank">@Shadow-隐</a>），失效时需要把节点删除，然后重新点击获取SS帐。	 

### 注意事项：
1. 使用Hosts科学上网时，需要把Autoproxy图标（右上角圆形指南针模样的图标）设置为禁用模式，也就是把它变成黑色。	 	
1. 使用Shadowsocks科学上网时，Autoproxy图标会自动变成智能模式（蓝色），如果还是不能访问的话，尝试把Autoproxy图标变成全局模式（绿色）。	 	 
1. 如果Autoproxy图标是蓝色或者绿色，而你又没有开启Shadowsocks，或者没有Shadowsocks帐号时就会无法上网，把它变回禁用模式（黑色）即可。

### 我想使用XX-Net该怎么做？(如果不用，则略过)
1. 打开XX-Net后 (需要配置appid)，把Autoproxy代理设置为GoAgent就可以了，另外可能需要导入证书。<a href="https://github.com/XX-net/XX-Net/wiki/How-to-use" target="_blank">详细</a>
1. 同时把配置文件夹下的..\chrome\SubScript\TalkwithWallace.uc.js 第101行最前面的双斜线//删除，保存后重启Firefox。


# Hosts 使用详细介绍
什么叫Hosts？在互联网服务器中网站都是以 IP 的形式存在的，域名是为了方便我们记住，而DNS则是介于域名和IP地址之间的服务。好比我们输入www.google.com，DNS就会帮我们把域名解析到IP地址上。Hosts 和 DNS 的作用类似，给域名网站指定一个 IP 地址，Hosts 可以说是本地的小DNS，打个通俗的比方：DNS就是全市的电话黄页，Hosts 就是你的个人通讯录。

### 注意事项:
1. 支持站点包括：Google, Youtube, Wikipedia,  Twitter ,Facebook, Instagram 等主流网站。
1. 使用Hosts上网时, 需要将拓展Autoproxy设置为禁用模式。
1. 所有网站都需要用https才能打开, 比如要用 https://www.twitter.com 才能打开Twitter。
1. 支持 Youtube视频播放，但可能需要等多一会。
1. Tumblr 只能打开首页，具体到某个用户的页面需要其他的工具。

### 注意：
Hosts 文件可能会有恶意劫持域名的风险，拿到别人的 hosts 先搜索一下里面有没有taobao.com, tmall.com, alipay.com, jd.com, weixin.qq.com等敏感网站，以及网上银行建行(ccb.com)、工行(icbc.com.cn) 和邮箱等，如果hosts里有这些国内的网站，极其有可能是被钓鱼了，他们做了个看起来一样的主页等着你输入卡号密码，这样你的帐号就会被盗。（淘宝和京东的域名出现在以127.0.0.1开头的广告拦截里比较正常）。

### 使用方法：
1. 如果你正在使用RC Firefox V8，打开三道杠按钮，右键点击"谈笑风生"按钮，选择"更新Hosts"可一键更新为奶酪在用的Hosts。
![](http://ww2.sinaimg.cn/large/7a6a15d5gy1fdmek8r94nj20da08cta0.jpg)
1. 如果你使用的是其他浏览器，又或者遇到了脚本无法使用的情况，则可以手动覆盖Hosts，CheesHosts 真实地址点 <a href="https://git.oschina.net/runningcheese/cheesehosts/raw/master/hosts" target="_blank">这里</a>。

### 各平台Hosts所在位置：
* Windows: 文件位于C:\windows\system32\drivers\etc\hosts
* Linux: 文件位于 /etc/hosts
* OSX：需要账户授权，文件位于\private\etc\hosts
* iOS：需越狱，文件位于\etc\hosts
* Android：需ROOT，文件位于\system\etc\hosts


# ShadowSocks 使用详细介绍
如果使用 Hosts 还是无法打开你要访问的网站时，则可以使用SS，使用时需要拥有SS帐号。如果你有SS帐号还是无法访问，可以尝试把拓展Autoproxy设置为全局模式。

### SS免费服务:
1. http://ss8.pm/ 每12小时更新一次密码，支持二维码 (速度不错，一直用这个)
1. http://dream.ren/ss.html 每6小时更新一次密码，支持二维码 (第一个是香港主机)
1. https://doub.io/sszhfx/ 每3天更新一次密码，支持二维码
1. https://freessr.xyz/ 每24小时更新一次密码，支持二维码
1. http://freess.org/#portfolio-preview 每天0:00更新一次密码，支持二维码
1. https://freevpnss.cc/ 每12小时更新一次密码
1. http://www.ishadowsocks.me/#free 每6小时更新一次密码
1. https://www.mianvpn.com/ 每6小时更新一次密码
1. https://plus.google.com/communities/103542666306656189846 关注Google+免费SS邀请码分享

### 使用方法：
1. 如果你正在使用RC Firefox V8，打开三道杠按钮，右键点击"谈笑风生"按钮，选择"获取SS帐号"则可获取SS免费帐号。(感谢 ss8.pm)
1. 如果你使用的是其他浏览器，右键选择 "二维码扫描" 可以快速输入SS帐号，不支持二维码的网站则需要手动添加。更多使用方法参考: SSR
![](http://ww1.sinaimg.cn/large/7a6a15d5gy1fcvovnnshtj20l40cl76m.jpg)
### 注意事项:
1. 免费的SS服务随时都有跑路的可能，注册时注意保护隐私，除了邮箱外，其他的内容随便填就可以了。
2. 需要更稳定的服务就得花钱买付费的服务了，一分钱一分货的原则, 价格贵些的, 可能速度更快, 更稳定。
