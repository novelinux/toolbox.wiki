## 安装搜狗拼音输入法

```
# yum list installed | grep ibus
# yum remove ibus
```

接下来安装fcitx

```
# yum install fcitx fcitx-pinyin fcitx-configtool
```
接下来去搜狗输入法Linux官网下载deb版本的，注意是32bit还是64bit：

http://pinyin.sogou.com/linux/?r=pinyin
我这里下载的是64bit版本的：sogoupinyin_1.2.0.0042_amd64.deb

安装dpkg包，切换为root用户：
```
yum install dpkg
```
接下来解压deb包，切换到当前用户：
在root/目下

```
mkdir sogou
cd sogoucp 
cp ../sogoupinyin_1.2.0.0042_amd64.deb .
```

```
ar vx sogoupinyin_1.2.0.0042_amd64.deb    #执行本句命令后会有如下提示：
x - debian-binary
x - control.tar.gz
x - data.tar.xz
```
接下来继续安装，切换到root用户，保持当前层级目录(~/sogou)不要变：
```
tar -Jxvf data.tar.xz  -C /
```
复制搜狗拼音的库，保持root用户：
```
cp /usr/lib/x86_64-linux-gnu/fcitx/fcitx-sogoupinyin.so  /usr/lib64/fcitx/
```

执行如下命令后重启，切换到当前用户执行：
fcitx
sogou-qimpanel

```
# yum install  im-chooser
# imsettings-switch   fcitx
```

