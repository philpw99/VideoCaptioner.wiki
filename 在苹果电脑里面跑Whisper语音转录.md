苹果电脑里面无法跑FasterWhisperXXL，因此语音转录就成了一个难题，通常可以用B接口或者J接口去做转录，但是这两个接口都有一些限制，不好用。
解决的方法应该是跑个本地的兼容Whisper API 的简易服务器，这里提供一个方案：
1. 安装 Python 3.10 和 Git
2. 打开命令行窗口，并且去你想要安装的路径，比如说 `/home/me/whisper`
3. 打入命令 `git clone https://github.com/ziozzang/Whisper-API-Server.git`
4. 打入命令 `cd Whisper-API-Server`
5. 建立一个PYTHON虚拟环境`python -m venv venv` ，当然你也可以用conda 来做这事。
6. 激活虚拟环境 `./venv/Scripts/activate`
7. 安装这个服务器需要的部件 `pip install flask jsonify torch faster_whisper`
8. 编辑主要文件 "api-server.py"，把其中的两个 "tiny.en" 换成 "large-v2"
9. 现在就可以跑 `python api_server.py` 你应该会看到它自动下载whisper模型并且聆听端口2638
10. 然后在VideoCaptioner里面把 转录模型 设为 WhisperAPI，然后BaseUrl 是 http://localhost:2638/v1 ，API KEY 随意无所谓。

现在你就可以让VideoCaptioner使用这个本地的Whisper来转录了。