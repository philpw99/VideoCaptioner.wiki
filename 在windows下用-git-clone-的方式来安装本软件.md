一般的用户可以下载程序包，可以尽快地上手，但这对老用户不大友好，因为下载后需要覆盖原来的文件，而且当程序里面需要一些小修改时就难以做到。
使用 git clone 的方式来安装，第一次会有点困难，但以后要升级就相对容易了，打个 git pull 的命令就完成升级。

（ 以下所说的“命令行”，是指 Windows 本身自带的 command prompt 或者 powershell ，使用其它的终端工具，如 bash 等会出错。）

首先，需要下载和安装[ git for windows ](https://git-scm.com/downloads/win) ，下载后进入命令行，打一下 `git` 看看能不能跑。<br>
同时也要安装[ python3 ](https://www.python.org/downloads/windows/)，目前最新版是3.14，不过我的所有测试都是在3.12版本运行通过的。

然后找个目录来进行安装，比如说`D:\MyApp`：
```
d:
cd \MyApp
git clone https://github.com/philpw99/VideoCaptioner.git
```
然后就会看到有个 `VideoCaptioner` 这样的文件夹出现了。<br>
`cd VideoCaptioner`<br>
建立一个名为 `.venv` 的虚拟 python 环境：<br>
`python -m venv .venv`<br>
激活这个环境<br>
`.venv\Script\activate.bat`<br>
在此环境下安装需要的python部件<br>
`cd source`<br>
`pip install -r requirements.txt`<br>
然后需要安装[ 7zip ](7-zip.org)，把里面的 7z.exe 和 7z.dll 复制到 `source\resource\bin` 这个目录里面去<br>
如果没有 `bin` 这个目录就建立它<br>
再下载[aria2](https://github.com/aria2/aria2/releases/)，把 aria2c.exe 也放进 bin 里面去。
最好把[ ffmpeg ](https://ffmpeg.org/download.html)也安装了，虽然程序可以自动下载并安装一个副本到bin里面。<br>
现在在刚才的命令行下面测试一下这些命令在 bin 里面是否有效
```
7z
aria2c
ffmpeg
```
如果这些命令都可以跑的话，那么就可以回去刚才的source目录，双击 run.bat 来跑我的 VideoCaptioner 分支了。

===============

如果需要程序升级的话，就打开一个新的命令行窗口，打入以下的命令 （以 D:\MyApp 为例 ）
```
D:
cd \MyApp
git pull https://github.com/philpw99/VideoCaptioner.git
```
程序就会自动升级到最新版本了。

