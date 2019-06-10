Welcome to the solo-auto wiki!
## 七牛云

- [solo-auto-v1.2.0-SNAPSHOT](http://downloads.echocow.cn/solo/soloauto-1.2.0-SNAPSHOT-fat.jar)
- [solo-auto-v1.1.0-SNAPSHOT](http://downloads.echocow.cn/solo/soloauto-1.1.0-SNAPSHOT-fat.jar)
- [solo-auto-v1.0.0-SNAPSHOT](http://downloads.echocow.cn/solo/soloauto-1.0.0-SNAPSHOT-fat.jar)

## github

- [Release](https://github.com/lizhongyue248/solo-auto/releases)

## 更新记录

### 2019-6-10 完成配置在线生成

- github地址：[solo-auto-ui](https://github.com/lizhongyue248/solo-auto-ui)
- 在线地址：[solo-auto-ui](https://lizhongyue248.github.io/solo-auto-ui/)

### 2019-3-18  v1.2.0-SNAPSHOT

- 删除默认复制的 `favicon` 两个文件，见 [issue](https://github.com/b3log/solo/issues/12706?utm_source=hacpai.com)
- 默认检测时间由 `6` 小时变为 `1` 小时
- 默认版本修改为 `v3.3.0`
- 延长 `EventBus` 等待时间

### 2019-3-13  v1.1.0-SNAPSHOT

- 添加 `tomcat` 部署方式自动检测更新
- 现 `homeDir` 末尾可以不添加文件分隔符 `/`
- 现 `startCommand` 开头可以不添加英文分号 `;`
- 添加 `debug` 参数开启运行时的文件路径获取详情

### 2019-3-12  v1.0.0-SNAPSHOT

- 独立模式部署

## 使用记录

- 2019-3-26 早 九点四十六，`centos + 独立部署`，自动升级至 v3.4.0 版本成功
	- ~~警告：DNS 解析出现一些小问题，不影响使用，但是可以改进。~~
	- 解决办法：不使用 `vertx` 自带的 dns 解析，使用本地 dns 解析 
	- 思路：每次更新都要上去修改 banner 图片的 url
	- 解决办法：直接配置 `solo-auto` 移动复制功能覆盖皮肤下的图片就好啦=-=好笨还去改 css

![v3.4.0](http://downloads.echocow.cn/file/2019/3/26/%E6%B7%B1%E5%BA%A6%E6%88%AA%E5%9B%BE_%E9%80%89%E6%8B%A9%E5%8C%BA%E5%9F%9F_20190326115917.png)


- 2019-3-18 晚 十二点，`centos + 独立部署`，自动升级至 v3.3.0 版本成功
	- ~~已知问题：点对点会由于下载比较慢的问题将错误信息的写入日志~~
	- 解决办法：完全丢弃超时响应
	- ~~已知问题：现在 favicon 可以自由配置~~
	- 解决办法：所以应该删除默认复制的两个文件

![v3.3.0](https://resources.echocow.cn/%E6%B7%B1%E5%BA%A6%E6%88%AA%E5%9B%BE_%E9%80%89%E6%8B%A9%E5%8C%BA%E5%9F%9F_20190318085800.png)

## 我的配置

2019 年 3 月 26 日

- `solo-auto.json`

```json
{  
    "startCommand":";nohup java -cp 'WEB-INF/lib/*:WEB-INF/classes' org.b3log.solo.Starter -lp 8765 >/root/solo-auto/soloInfo.log 2>&1 &",  
    "version":"v3.4.0",  	
    "otherFiles":[  
        "skins/Finding/images/header-bg.jpg"  
    ]  
}
```
- 启动命令
```
nohup java -jar soloauto-1.2.0-SNAPSHOT-fat.jar -conf solo-auto.json >/dev/null 2>&1 &
```