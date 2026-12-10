# 搬瓦工被墙、IP被封怎么办：检测方法和搬瓦工换IP步骤

怀疑搬瓦工被墙，先做一次对照：国外能连、国内各地都连不上，才是 IP 被封；国内外都连不上，是服务器没开机或防火墙的问题，不用花钱换 IP。确认被封以后有三种办法：付费换 IP（**7.39 美元**一次，数据不动）、等 IP 解除后免费迁移机房、ECOMMERCE SLA 套餐每两周免费换一次。还没买的，[40G CN2 GIA-E](https://www.bwg-cn88.com/9.html?f=gh-ip)（$89.99/季）可以在多个机房之间免费迁移，迁移一次换一个新 IP。

**目录**：[**在售套餐和价格**](#在售套餐哪几款换-ip-更方便) · [IP 检测](#搬瓦工ip检测三步判断是不是被封) · [检测脚本](#用脚本检测一条命令看通不通) · [被封了怎么办](#搬瓦工ip被封了怎么办三种办法) · [换 IP 步骤](#搬瓦工换ip步骤付费换四步) · [免费迁移](#免费的办法迁移机房换-ip) · [换完要改的](#换完-ip-要改的四个地方) · [常见问题](#常见问题)

## 在售套餐：哪几款换 IP 更方便

三个系列换 IP 的办法不一样：ECOMMERCE SLA 每两周可以免费换一次，CN2 GIA-E 和 KVM PROMO 靠免费迁移机房换。按用途选，三款里挑一款：

<!-- 推荐套餐三张卡：由 businesses/bwg/github/cards.py 生成，改内容改 cards.json -->
<table>
<thead>
<tr><th width="400" align="center">最在意 IP，要能直接换</th><th width="400" align="center">建站、长期用 · 推荐</th><th width="400" align="center">只是练手</th></tr>
</thead>
<tbody>
<tr><td align="center">40G ECOMMERCE SLA</td><td align="center"><b>40G CN2 GIA-E</b></td><td align="center">40G KVM PROMO</td></tr>
<tr><td align="center">$116.99&nbsp;/&nbsp;季</td><td align="center"><b>$89.99&nbsp;/&nbsp;季</b></td><td align="center">$52.99&nbsp;/&nbsp;半年</td></tr>
<tr><td align="center">2 GB 内存 · 40 GB 硬盘</td><td align="center">2 GB 内存 · 40 GB 硬盘</td><td align="center">2 GB 内存 · 40 GB 硬盘</td></tr>
<tr><td align="center">每两周可免费换一次 IP</td><td align="center">多个机房可免费迁移</td><td align="center">多个机房可免费迁移</td></tr>
<tr><td align="center">洛杉矶，独享核心</td><td align="center">迁移一次换一个新 IP</td><td align="center">折合每月不到 9 美元</td></tr>
<tr><td align="center"><a href="https://www.bwg-cn88.com/60.html?f=gh-ip">查看购买页</a></td><td align="center"><a href="https://www.bwg-cn88.com/9.html?f=gh-ip">查看购买页</a></td><td align="center"><a href="https://www.bwg-cn88.com/24.html?f=gh-ip">查看购买页</a></td></tr>
</tbody>
</table>

价格和库存以购买页为准。要更大的配置，看[全部在售方案](https://www.bwg-cn88.com/all.html?f=gh-ip)。

## 搬瓦工IP检测：三步判断是不是被封

搬瓦工IP检测不能只在自己电脑上 ping，要同时看国外和国内。三步做完大约 5 分钟。

**第一步：确认服务器开着。** 打开 KiwiVM 面板，Status 是 Running 才算开机；没开就点 Start，等半分钟再试。

**第二步：国内外对照着测。** 用多地 ping 工具（ping.pe 有全球各地的测试点，ITDOG 有国内各省三网的测试点），输入服务器 IP，对照下面的表：

<table>
<thead>
<tr><th width="59" align="center">国外测</th><th width="229" align="center">国内测</th><th width="357" align="left">说明什么</th><th width="423" align="left">下一步</th></tr>
</thead>
<tbody>
<tr><td align="center">不通</td><td align="center">不通</td><td align="left">服务器没开机，或防火墙把自己挡住了</td><td align="left">回第一步，再做第三步</td></tr>
<tr><td align="center">通</td><td align="center">各地、三网全部不通</td><td align="left">IP 在国内被封</td><td align="left">换个时间再测一次，确认后看“被封了怎么办”</td></tr>
<tr><td align="center">通</td><td align="center">部分地区不通或丢包高</td><td align="left">线路拥堵，IP 没问题</td><td align="left">晚高峰更明显，不用换 IP</td></tr>
<tr><td align="center">通</td><td align="center">通，只是某个端口连不上</td><td align="left">端口或服务的问题</td><td align="left">查服务有没有启动、防火墙有没有放行</td></tr>
</tbody>
</table>

<img src="images/how-to-judge.png" alt="国内外对照测的四种结果：都不通是服务器的问题，国外通、国内各地全不通才是 IP 被封" width="100%">

*图：四种结果各说明什么。只有“国外通、国内各地全不通”才是 IP 被封。*

有的网络不回应 ping。ping 全部不通时，再用 ITDOG 的 TCPing 测一下 SSH 端口；ping 和端口在国内都不通，才能确定。

**第三步：排除防火墙。** 迁移机房换过 IP 的，防火墙规则里如果还写着旧 IP，会把自己锁在外面，现象和被封一样。在 KiwiVM 的 Root shell 网页终端里看规则：

```bash
iptables -L -n; iptables -L -n -t nat
```

结果里出现旧 IP，就改掉那一条。

## 用脚本检测：一条命令看通不通

我们把“ping 加端口”这一步写成了一个脚本，放在这个组织的仓库里：

**[bandwagonhost-ip-check](https://github.com/bandwagonhost-ip-blocked/bandwagonhost-ip-check)**：只用系统自带的 `ping` 和 `bash`，不安装任何东西。在国内的电脑上跑一次，再找一台国外的机器跑一次，两边一对照就有结论。

```bash
git clone https://github.com/bandwagonhost-ip-blocked/bandwagonhost-ip-check.git
cd bandwagonhost-ip-check
bash bwg-ip-check.sh 你的服务器IP 22 80 443
```

下面是云服务器上的测试结果，地址最后一段已隐去。IP 通、SSH 端口不通的情况：

```text
检测对象    162.244.241.x
ping        通，丢包 0%，平均 137.599 ms
端口 22     不通
端口 80     通
端口 443    通
----
结论：IP 是通的，有的端口通、有的不通。不通的端口查服务和防火墙。
```

<details>
<summary>完全不通时的输出</summary>

```text
检测对象    192.0.2.x
ping        不通（5 个包全丢）
端口 22     不通
----
结论：从这台电脑完全连不上这个 IP。
下一步：换一台国外的机器再跑一次。国外也不通，是服务器没开机或防火墙的问题；
        国外通、国内各地都不通，才是 IP 在国内被封。
```

</details>

## 搬瓦工IP被封了怎么办：三种办法

确认搬瓦工IP被封以后，按急不急、买的是什么套餐来选：

<table>
<thead>
<tr><th width="181" align="left">办法</th><th width="200" align="center">费用</th><th width="345" align="left">前提</th><th width="206" align="left">适合谁</th></tr>
</thead>
<tbody>
<tr><td align="left">付费换 IP</td><td align="center">7.39 美元一次</td><td align="left">没有前提，被封期间也能申请</td><td align="left">急着用</td></tr>
<tr><td align="left">迁移机房</td><td align="center">免费</td><td align="left">IP 要连续 7 天不在封锁名单上</td><td align="left">不急，可以等</td></tr>
<tr><td align="left">SLA 套餐免费换</td><td align="center">免费，每两周一次</td><td align="left">只限 ECOMMERCE SLA 套餐</td><td align="left">已经买了这个套餐</td></tr>
</tbody>
</table>

<img src="images/change-ip-3-ways.png" alt="搬瓦工换 IP 的三种办法：付费换 7.39 美元一次，迁移机房免费，SLA 套餐每两周免费一次" width="100%">

*图：三种办法的费用和前提，内容和上面的表一样。*

重装系统、重启、关机再开机，都不会换 IP。

## 搬瓦工换IP步骤：付费换四步

搬瓦工换IP最快的是付费换，数据都保留：

1. **记下用到旧 IP 的地方**：域名解析、CDN 的源站地址、防火墙规则、SSH 客户端里保存的地址。
2. **打开申请页**：登录客户区，把浏览器地址栏里域名后面的部分改成 `/ipchange.php`，回车，打开 Request IP Change 页面。页面上会显示这次的费用。
3. **提交并付款**：在列表里找到要换的那台，点 Request IP Change。系统会开一张工单并发来一封说明邮件，按邮件付款。
4. **等换好的通知**：官方随机分配一个新 IP，验证各地能访问后发邮件。KiwiVM 主页面的 Public IP address 变成新地址，就是换好了。

> [!WARNING]
> 换 IP 的费用不退，换好以后旧 IP 会被删除。名下有几台服务器的，先核对 IP 再点，别把没问题的那台换了。

每一步的截图见 [搬瓦工换 IP 教程](https://www.bwhguide.com/tutorials/change-ip/)。

## 免费的办法：迁移机房换 IP

IP 没被封，或者已经连续 7 天不在封锁名单上，可以免费迁移：KiwiVM 左侧点 Migrate to another DC，选一个新机房，开始迁移。迁完 IPv4 一定会变，数据不丢，停机几秒到几分钟。整块硬盘会传到新机房，这部分算进当月流量。步骤见 [搬瓦工换机房教程](https://www.bwhguide.com/tutorials/migrate/)。

## 换完 IP 要改的四个地方

1. 先测新 IP 在国内三网通不通，没问题再改别的。
2. 域名的 DNS 解析改成新 IP；用了 CDN 的，改 CDN 里的源站地址。
3. 防火墙规则里写死的旧 IP 改掉。
4. SSH 客户端、FTP、数据库工具里保存的地址改成新 IP。第一次连新 IP 会提示这是没连过的主机，输入 yes 继续。

不确定配置文件里有没有写死旧 IP，在服务器上搜一遍，把 `1.2.3.4` 换成旧 IP：

```bash
grep -rnF "1.2.3.4" /etc /usr/local 2>/dev/null
iptables-save | grep -F "1.2.3.4"
```

两条命令都没有输出，说明没有写死的地方。

## 常见问题

### 怕 IP 出问题，买哪个套餐换 IP 更方便？

ECOMMERCE SLA 最方便，每两周可以免费换一次。CN2 GIA-E 和 KVM PROMO 靠迁移机房换，免费，但被封期间用不了，只能付费换或者等。三款的入口在[上面](#在售套餐哪几款换-ip-更方便)。

### 搬瓦工被墙了能退款吗？

不能。按官方服务条款，IP 在黑名单或封锁名单上的服务器不在 30 天退款范围内。

### 被封的 IP 多久能恢复？

官方没有给出时间，有的过一段时间能恢复，有的一直不恢复。急着用就付费换；不急就每隔几天测一次，连续 7 天不在名单上以后可以免费迁移。

### 换 IP 会丢数据吗？

不会。付费换 IP 只换地址，服务器上的数据都保留；迁移机房也不丢数据。动手之前在 KiwiVM 里做一个快照更稳妥。

### 端口被封和 IP 被封怎么区分？

国内各地 ping 都通，只有某一个端口各地都连不上，问题在这个端口或上面的服务。ping 和所有端口在国内都不通、国外正常，才是 IP 的问题。

[回到在售套餐和价格](#在售套餐哪几款换-ip-更方便)
