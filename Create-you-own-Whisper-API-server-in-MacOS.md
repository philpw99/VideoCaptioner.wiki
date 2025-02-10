If you are using MacOS, you are out of luck with this program, because the best way to transcribe a video is using Whisper. Yet so far FasterWhisperXXL is not available for Mac.
So you are stuck with B Connection or J Connection, both are online services which impose quite a lot of limits.
The solution is to setup your own service which is compatible with Whisper API.
Here is one example to do such:

1. Install HomeBrew by [using their official installation script](https://brew.sh/).
2. Install Python 3.10 `brew install python@3.10` and git `brew install git`
3. Run command `git clone https://github.com/ziozzang/Whisper-API-Server.git`
4. `cd Whisper-API-Server`
5. Create a virtual environment by command `python3.10 -m venv venv`
6. Activate this environment by command `venv/bin/activate`
7. Install necessary components `pip install flask jsonify soundfile torch faster_whisper`
8. Edit the main file `api-server.py` and replace the "tiny.en" to "large-v2" or "large-v3-turbo"
9. Run `python3.10 api_server.py` You should see the program download the model and start listening on port 2638
10. You need to set transcribe model inside VideoCaptioner to "Whisper API", Url is "http://localhost:2638/v1" API key can be anything.

Now you can set VideoCaptioner to use this local Whisper Server for voice transcribing.
