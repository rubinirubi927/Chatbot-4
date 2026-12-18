

<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Nova AI Chatbot</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: #f3f0ff;
    height: 100vh;
    display: flex;
    flex-direction: column;
}

header {
    background: linear-gradient(120deg,#5635d9,#a15be8);
    color: white;
    padding: 18px 30px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    box-shadow: 0 3px 15px #0002;
}

.logo {
    font-size: 25px;
    font-weight: bold;
}

.status {
    font-size: 13px;
    color: #d7ffd9;
}

.container {
    flex: 1;
    display: flex;
    justify-content: center;
    padding: 20px;
    min-height: 0;
}

.chatbox {
    width: 100%;
    max-width: 1100px;
    background: white;
    border-radius: 18px;
    display: flex;
    flex-direction: column;
    overflow: hidden;
    box-shadow: 0 5px 30px #47318b20;
}

.chat-header {
    padding: 18px 25px;
    background: #faf8ff;
    border-bottom: 1px solid #eee;
}

.chat-header h2 {
    color: #633bd5;
    font-size: 21px;
}

.chat-header p {
    color: #888;
    margin-top: 5px;
    font-size: 13px;
}

.api-area {
    padding: 12px 20px;
    border-bottom: 1px solid #eee;
    display: flex;
    gap: 10px;
}

.api-area input {
    flex: 1;
    min-width: 0;
    padding: 12px;
    border: 1px solid #ddd;
    border-radius: 9px;
    outline: none;
}

.api-area button {
    background: #6841dc;
    color: white;
    border: none;
    padding: 0 18px;
    border-radius: 9px;
    cursor: pointer;
}

.messages {
    flex: 1;
    overflow-y: auto;
    padding: 25px;
    display: flex;
    flex-direction: column;
    gap: 18px;
}

.welcome {
    margin: auto;
    text-align: center;
    color: #777;
    padding: 25px;
}

.welcome .emoji {
    font-size: 55px;
}

.welcome h1 {
    color: #7045dc;
    margin: 15px 0;
}

.welcome p {
    line-height: 1.7;
}

.message {
    max-width: 78%;
    padding: 14px 18px;
    border-radius: 14px;
    line-height: 1.6;
    white-space: pre-wrap;
    overflow-wrap: anywhere;
}

.user {
    align-self: flex-end;
    background: #7045dc;
    color: white;
    border-bottom-right-radius: 3px;
}

.bot {
    align-self: flex-start;
    background: #f1edff;
    color: #29213d;
    border-bottom-left-radius: 3px;
}

.typing {
    color: #888;
    font-size: 14px;
    padding: 10px;
}

.input-area {
    padding: 18px 22px;
    border-top: 1px solid #eee;
    display: flex;
    gap: 12px;
    background: white;
}

.input-area input {
    flex: 1;
    min-width: 0;
    padding: 15px;
    border: 1px solid #ddd;
    border-radius: 12px;
    outline: none;
    font-size: 15px;
}

.input-area input:focus,
.api-area input:focus {
    border-color: #7045dc;
}

.send {
    background: #7045dc;
    color: white;
    border: none;
    padding: 0 25px;
    border-radius: 12px;
    font-size: 20px;
    cursor: pointer;
}

.clear {
    background: white;
    border: 1px solid #7045dc;
    color: #7045dc;
    padding: 0 17px;
    border-radius: 12px;
    cursor: pointer;
}

button:hover {
    opacity: .85;
}

button:disabled {
    opacity: .5;
    cursor: not-allowed;
}

footer {
    text-align: center;
    padding: 8px;
    font-size: 11px;
    color: #999;
    background: white;
}

@media(max-width:600px) {
    header {
        padding: 15px;
    }

    .logo {
        font-size: 20px;
    }

    .container {
        padding: 8px;
    }

    .chatbox {
        border-radius: 12px;
    }

    .messages {
        padding: 15px;
    }

    .message {
        max-width: 90%;
    }

    .input-area {
        padding: 12px;
        gap: 7px;
    }

    .send {
        padding: 0 17px;
    }

    .clear {
        padding: 0 10px;
    }
}
</style>
</head>

<body>

<header>
    <div class="logo">🤖 Nova AI</div>
    <div class="status">● AI Assistant Online</div>
</header>

<div class="container">
<div class="chatbox">

    <div class="chat-header">
        <h2>Nova AI Assistant</h2>
        <p>Your smart AI chatbot powered by Google Gemini</p>
    </div>

    <div class="api-area">
        <input type="password" id="apiKey"
        placeholder="Enter your Gemini API Key">
        <button onclick="saveKey()">Save Key</button>
    </div>

    <div class="messages" id="messages">
        <div class="welcome" id="welcome">
            <div class="emoji">✨</div>
            <h1>Hello! Welcome to Nova AI</h1>
            <p>Ask me anything. I can answer questions,<br>
            explain topics, help with coding and much more!</p>
        </div>
    </div>

    <div class="input-area">
        <input type="text" id="question"
        placeholder="Ask your question here..."
        onkeydown="if(event.key==='Enter') sendMessage()">

        <button class="send" id="sendBtn"
        onclick="sendMessage()">➤</button>

        <button class="clear" onclick="clearChat()">Clear</button>
    </div>

    <footer>Nova AI can make mistakes. Verify important information.</footer>

</div>
</div>

<script>
const API_URL =
"https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent";

let apiKey = "";
let conversation = [];
let busy = false;

function saveKey() {
    const key = document.getElementById("apiKey").value.trim();

    if (!key) {
        alert("Please enter your Gemini API Key!");
        return;
    }

    apiKey = key;
    alert("API Key saved for this session!");
}

function addMessage(text, type) {
    const messages = document.getElementById("messages");

    const welcome = document.getElementById("welcome");
    if (welcome) welcome.remove();

    const div = document.createElement("div");
    div.className = "message " + type;
    div.textContent = text;

    messages.appendChild(div);
    messages.scrollTop = messages.scrollHeight;

    return div;
}

async function sendMessage() {

    if (busy) return;

    const input = document.getElementById("question");
    const question = input.value.trim();

    if (!question) return;

    if (!apiKey) {
        alert("First enter and save your Gemini API Key!");
        return;
    }

    input.value = "";
    addMessage(question, "user");

    busy = true;
    document.getElementById("sendBtn").disabled = true;

    const loading = addMessage("Nova AI is thinking...", "typing");

    const newConversation = [
        ...conversation,
        {
            role: "user",
            parts: [{ text: question }]
        }
    ];

    try {

        const response = await fetch(API_URL + "?key=" + encodeURIComponent(apiKey), {
            method: "POST",
            headers: {
                "Content-Type": "application/json"
            },
            body: JSON.stringify({
                contents: newConversation,
                generationConfig: {
                    temperature: 0.7,
                    maxOutputTokens: 2048
                }
            })
        });

        const data = await response.json();

        if (!response.ok) {
            throw new Error(
                data.error?.message || "Gemini API request failed"
            );
        }

        const answer =
            data.candidates?.[0]?.content?.parts
            ?.map(part => part.text || "")
            .join("")
            .trim();

        if (!answer) {
            throw new Error("No answer received from Gemini.");
        }

        conversation = [
            ...newConversation,
            {
                role: "model",
                parts: [{ text: answer }]
            }
        ];

        loading.remove();
        addMessage(answer, "bot");

    } catch (error) {

        loading.remove();

        addMessage(
            "Error: " + error.message +
            "\n\nPlease check your API key and try again.",
            "bot"
        );

    } finally {

        busy = false;
        document.getElementById("sendBtn").disabled = false;
        input.focus();

    }
}

function clearChat() {
    conversation = [];

    document.getElementById("messages").innerHTML = `
        <div class="welcome" id="welcome">
            <div class="emoji">✨</div>
            <h1>Hello! Welcome to Nova AI</h1>
            <p>Ask me anything. I can answer questions,<br>
            explain topics, help with coding and much more!</p>
        </div>
    `;
}
</script>

</body>
</html>
