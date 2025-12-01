simple-online-chat/
├─ server.js
const express = require('express');
const http = require('http');
const WebSocket = require('ws');

const app = express();
const server = http.createServer(app);
const wss = new WebSocket.Server({ server });

app.use(express.static('public'));

wss.on('connection', ws => {
  ws.send(JSON.stringify({ user: '系统', text: '欢迎来到聊天室', time: Date.now() }));

  ws.on('message', msg => {
    // 广播收到的消息
    wss.clients.forEach(client => {
      if (client.readyState === WebSocket.OPEN) {
        client.send(msg);
      }
    });
  });
});

const PORT = process.env.PORT || 8080;
server.listen(PORT, () => {
  console.log(`服务器已启动，端口 ${PORT}`);
});

├─ package.json
{
  "name": "simple-online-chat",
  "version": "1.0.0",
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "express": "^4.18.2",
    "ws": "^8.13.0"
  }
}

└─ public/
{
  "name": "simple-online-chat",
  "version": "1.0.0",
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "express": "^4.18.2",
    "ws": "^8.13.0"
  }
}
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <title>在线聊天室</title>
  <style>
    body { font-family: Arial; padding: 20px; }
    #chat { border:1px solid #ccc; padding:10px; height:400px; overflow-y: scroll; }
    #message { width: 75%; }
    #send { width: 20%; }
    .user { font-weight: bold; }
    .time { color: gray; font-size: 0.8em; margin-left: 5px; }
  </style>
</head>
<body>
  <h2>在线聊天室</h2>
  用户名: <input id="username" placeholder="昵称" /> <br><br>
  <div id="chat"></div>
  <input id="message" placeholder="输入消息..." /><button id="send">发送</button>

  <script>
    const chat = document.getElementById('chat');
    const msgInput = document.getElementById('message');
    const sendBtn = document.getElementById('send');
    const userInput = document.getElementById('username');

    const ws = new WebSocket(`ws://${window.location.host}`);

    ws.onmessage = event => {
      const msg = JSON.parse(event.data);
      const time = new Date(msg.time).toLocaleTimeString();
      chat.innerHTML += `<div><span class="user">${msg.user}</span><span class="time">[${time}]</span>: ${msg.text}</div>`;
      chat.scrollTop = chat.scrollHeight;
    };

    sendBtn.onclick = () => {
      const user = userInput.value || '匿名';
      const text = msgInput.value;
      if (text) {
        ws.send(JSON.stringify({ user, text, time: Date.now() }));
        msgInput.value = '';
      }
    };

    msgInput.addEventListener('keyup', e => { if (e.key === 'Enter') sendBtn.click(); });
  </script>
</body>
</html>


    └─ index.html
