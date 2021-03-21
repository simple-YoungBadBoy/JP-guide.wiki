**因为akamai的原因，我们对nike进行了升级，对US/GB/JP进行了升级，走IOS端。**

需要大家自行进行token和sensor的操作，尤其是sensor.

##### 需要的材料：

1. 需要一台IOS手机，不管什么型号.
2. 提前下载好nike app，登录好账号.
3. 需要一台windows电脑（本地，不是server）.
4. 关闭电脑+手机的vpn.
5. 下载需要的文件（ios gen sensor.zip），放在本地的windows电脑上.

##### 步骤：

1. 解压ios gen sensor，得到如下文件：

![](https://cdn.discordapp.com/attachments/715469242673266688/823074840197464074/unknown.png)

2.进入mixer-sensor，打开mixer_sensor.cmd

![](https://cdn.discordapp.com/attachments/715469242673266688/823075088286482492/unknown.png)

3.记录下需要的你本地的ipv4地址(如果不在最下面，那就再上面找，总会有的。)

![](https://cdn.discordapp.com/attachments/715469242673266688/823075397969248256/unknown.png)

我的就是192.168.0.131（后续手机会用到）

4.点击cmd，按任意键继续，得到这个界面，就表示PC端的事情基本完成了：

![](https://cdn.discordapp.com/attachments/715469242673266688/823075771953577994/unknown.png)

5.返回文件夹，找到解压后得到的视频，打开视频一步步操作，记住，一个都不能少！

6.操作完成后，进入nike app，加一个商品到购物车，然后购物车和首页来回点击。你会发现mixer-sensor文件夹中会多出一个当时日期的txt，这个文件的内容就是我们要的sensor。

7.到mixer 至少v1.4.6以上的版本，进入account界面，导入sensor

![](https://cdn.discordapp.com/attachments/715469242673266688/823081477931401236/unknown.png)

8.gen cookie，如果你有10个账号，就最少gen 10个cookie.

9.再次进去account界面，**选择site为CN**，然后添加账号（至少和cookie 1:1），**然后点击save**

10.切换到dashboard，查看token的数量有没有增加，如果>=1，你的操作就完成了，后续可以测试跑US袜子试试，能不能跑通.

PS:

1. gen sensor操作完成，就可以去手机wifi设置那里将http代理设置为关闭，不然可能会影响其他软件的使用。 

2. sensor过期时间大概是10天，大家可以在8-9天进行一次删除，然后重复以上步骤，打开手机重新gen。

3. token会自动刷新，还没有测出边界值在哪里，如果后续有边界值，会提前跟大家说。