* 配置文件的组成
1. config.json[本地]  
2. version.json[远端]

* 如何配置
### 本地config.json:  
位处于更新器同目录的Updater文件夹下
![](https://github.com/panda2134/MCModpackUpdater/blob/master/pic/config1.PNG)  
![](https://github.com/panda2134/MCModpackUpdater/blob/master/pic/config2.PNG)  
打开将<p>http://example.com/example.json</p>替换为远端version.json的路径即可

### 远端version.json:  
此文件仅需整合作者配置  
此文件需上传至HTTP服务器(其他网盘等也可，只要有直链)  
![](https://github.com/panda2134/MCModpackUpdater/blob/master/pic/remotecfg.PNG)
url后填写整合包路径(zip压缩包)的直链  
version填写此版本的整合的版本号  
desc填写此版本的整合的注释  

注：整合压缩包内部应如图  
![](https://github.com/panda2134/MCModpackUpdater/blob/master/pic/modpackzip.PNG)