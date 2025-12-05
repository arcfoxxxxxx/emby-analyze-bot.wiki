进入项目目录:
cd ~/emby-analyze-bot
创建虚拟环境并激活:
python3 -m venv venv
source venv/bin/activate
安装依赖
pip install --upgrade pip
pip install -r requirements.txt
配置环境变量
cp .env.example .env
nano .env
填写：
TELEGRAM_API_ID=你的API_ID
TELEGRAM_API_HASH=你的API_HASH
BOT_TOKEN=你的Bot Token
保存后退出 (Ctrl+O → Enter → Ctrl+X)

测试运行 Bot
python main.py
终端会显示：Bot 已启动，当前 Emby bots: []
说明 Bot 已经运行，可以接受用户转发的 Emby bot
后台运行 Bot
nohup python main.py > log.txt 2>&1 &
tail -f log.txt


