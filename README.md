ritwik-india-first-ai/
│
├─ frontend/
│   ├─ index.html          <-- Home page
│   ├─ ai.html             <-- AI Tools page (Text, Chat, Image, Voice)
│   ├─ style.css           <-- Styling
│   ├─ script.js           <-- General JS
│   └─ ai.js               <-- API calls to backend
│
├─ backend/
│   └─ api.js              <-- Node.js serverless backend
│
├─ assets/
│   ├─ logo.png
│   ├─ facebook.png
│   └─ youtube.png
│
├─ package.json            <-- Node dependencies
└─ README.md               <-- Setup & deployment guide<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Ritwik India-first AI</title>
<link rel="stylesheet" href="style.css">
</head>
<body>
<h1>Welcome to Ritwik India-first AI App</h1>
<a href="ai.html">Go to AI Tools</a>
</body>
</html><!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AI Tools</title>
<link rel="stylesheet" href="style.css">
<script src="ai.js" defer></script>
</head>
<body>
<h1>AI Tools</h1>

<h2>Text Analyzer</h2>
<textarea id="aiInput" placeholder="Enter text"></textarea>
<button onclick="analyzeText()">Analyze</button>
<p id="aiResult"></p>

<h2>Chat AI</h2>
<input id="chatInput" placeholder="Ask me anything">
<button onclick="chatAI()">Send</button>
<p id="chatOutput"></p>

<h2>Image Generator</h2>
<input id="imagePrompt" placeholder="Enter image prompt">
<button onclick="generateImage()">Generate</button>
<div id="imageResult"></div>

<h2>Voice Assistant</h2>
<button onclick="playVoice()">Play Welcome Voice</button>

</body>
</html>[17/02/26, 11:47:07 AM] ritwikspandey: const API_URL = "/api.js";

async function analyzeText() {
  const input = document.getElementById("aiInput").value;
  const res = await fetch(API_URL,{
    method:"POST",
    headers:{"Content-Type":"application/json"},
    body: JSON.stringify({type:"analyze", input})
  });
  const data = await res.json();
  document.getElementById("aiResult").innerText = data.result;
}

async function chatAI() {
  const input = document.getElementById("chatInput").value;
  const res = await fetch(API_URL,{
    method:"POST",
    headers:{"Content-Type":"application/json"},
    body: JSON.stringify({type:"chat", input})
  });
  const data = await res.json();
  document.getElementById("chatOutput").innerText = data.result;
}

async function generateImage() {
  const prompt = document.getElementById("imagePrompt").value;
  const res = await fetch(API_URL,{
    method:"POST",
    headers:{"Content-Type":"application/json"},
    body: JSON.stringify({type:"image", input: prompt})
  });
  const data = await res.json();
  const img = document.createElement("img");
  img.src = data.imageUrl;
  img.width = 400;
  document.getElementById("imageResult").innerHTML = "";
  document.getElementById("imageResult").appendChild(img);
}

function playVoice() {
  const msg = new SpeechSynthesisUtterance("Welcome to Ritwik India-first AI!");
  window.speechSynthesis.speak(msg);
}
[17/02/26, 11:47:20 AM] ritwikspandey: import fetch from "node-fetch";

export default async function handler(req,res){
  const { type, input } = req.body;
  const API_KEY = process.env.OPENAI_API_KEY;

  if(type==="chat" || type==="analyze"){
    const response = await fetch("https://api.openai.com/v1/chat/completions", {
      method:"POST",
      headers:{
        "Content-Type":"application/json",
        "Authorization":⁠ Bearer ${API_KEY} ⁠
      },
      body: JSON.stringify({
        model:"gpt-4",
        messages:[{role:"user", content: input}]
      })
    });
    const data = await response.json();
    res.json({ result: data.choices[0].message.content });
  }

  if(type==="image"){
    const response = await fetch("https://api.openai.com/v1/images/generations", {
      method:"POST",
      headers:{
        "Content-Type":"application/json",
        "Authorization":⁠ Bearer ${API_KEY} ⁠
      },
      body: JSON.stringify({ prompt: input, n:1, size:"512x512" })
    });
    const data = await response.json();
    res.json({ imageUrl: data.data[0].url });
  }
}# Ritwik India-first AI App

भारत का पहला AI ऐप – Text, Chat, Image, Voice  
AI एजेंट के साथ निर्माण करें और सीधे Codespace में चलाएँ।  

## Features
•⁠  ⁠Text Analyzer
•⁠  ⁠Chat AI
•⁠  ⁠Image Generator
•⁠  ⁠Voice Assistant

## Setup & Deployment
1.⁠ ⁠GitHub से repository download करें या Codespace में open करें
2.⁠ ⁠Terminal में dependencies install करें: npm install
3.⁠ ⁠⁠ .env ⁠ फ़ाइल बनाएं और अपनी OpenAI API Key डालें:
   OPENAI_API_KEY=<Your_OpenAI_Key>
4.⁠ ⁠Backend server start करें: npm start
5.⁠ ⁠Frontend test करें: frontend/index.html → ai.html
6.⁠ ⁠Update और Push करें GitHub पर:
   git add .
   git commit -m "Update AI app"
   git push origin main
7.⁠ ⁠Optional: Vercel / Render पर deploy करें → Live AI app ready
