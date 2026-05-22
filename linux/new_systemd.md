nano /etc/systemd/system/yt-downloader.service


[Unit]
Description=YouTube Downloader Flask App
After=network.target

[Service]
Type=simple
User=root
WorkingDirectory=/root/yt-downloader-ui
Environment="PATH=/root/yt-downloader-ui/venv/bin:/usr/local/bin:/usr/bin:/bin"
ExecStart=/root/yt-downloader-ui/venv/bin/python app.py
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target



systemctl daemon-reload
systemctl enable yt-downloader
systemctl start yt-downloader
systemctl status yt-downloader
