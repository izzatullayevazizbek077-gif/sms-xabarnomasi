# sms-xabarnomasi
<!DOCTYPE html>
<html lang="uz">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SMS Yuborish Xizmati</title>
    <style>
        * { box-sizing: border-box; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; }
        body {
            background: #f0f2f5;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
        }
        .card {
            background: #fff;
            padding: 30px;
            border-radius: 12px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
            width: 100%;
            max-width: 400px;
        }
        h2 { margin-top: 0; color: #1a1a1a; text-align: center; }
        label { display: block; margin-bottom: 6px; font-weight: 600; color: #444; }
        input, textarea {
            width: 100%;
            padding: 12px;
            margin-bottom: 16px;
            border: 1px solid #ccc;
            border-radius: 8px;
            font-size: 15px;
        }
        input:focus, textarea:focus { border-color: #0066ff; outline: none; }
        button {
            width: 100%;
            padding: 12px;
            background: #0066ff;
            color: white;
            border: none;
            border-radius: 8px;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
            transition: background 0.3s;
        }
        button:hover { background: #0052cc; }
        button:disabled { background: #99c2ff; cursor: not-allowed; }
        .status {
            margin-top: 15px;
            text-align: center;
            font-size: 14px;
            padding: 10px;
            border-radius: 6px;
            display: none;
        }
        .success { background: #d4edda; color: #155724; display: block; }
        .error { background: #f8d7da; color: #721c24; display: block; }
        .char-count { font-size: 12px; color: #777; text-align: right; margin-top: -12px; margin-bottom: 14px; }
    </style>
</head>
<body>

<div class="card">
    <h2>📩 SMS Yuborish</h2>
    <form id="smsForm">
        <label for="phone">Telefon raqami:</label>
        <input type="text" id="phone" placeholder="998901234567" maxlength="12" required>

        <label for="count">Nechta SMS yuborilsin (1 - 20):</label>
        <input type="number" id="smsCount" value="1" min="1" max="20" required>

        <label for="message">Xabar matni:</label>
        <textarea id="message" rows="4" placeholder="Xabaringizni shu yerga yozing..." maxlength="160" required></textarea>
        <div class="char-count"><span id="charCount">0</span> / 160</div>

        <button type="submit" id="sendBtn">Yuborish</button>
    </form>
    <div id="status" class="status"></div>
</div>

<script>
    const messageInput = document.getElementById('message');
    const charCountSpan = document.getElementById('charCount');
    const form = document.getElementById('smsForm');
    const statusDiv = document.getElementById('status');
    const sendBtn = document.getElementById('sendBtn');

    messageInput.addEventListener('input', () => {
        charCountSpan.textContent = messageInput.value.length;
    });

    form.addEventListener('submit', async (e) => {
        e.preventDefault();
        
        const phone = document.getElementById('phone').value.replace(/\D/g, '');
        const count = parseInt(document.getElementById('smsCount').value, 10);
        const message = messageInput.value.trim();

        if (phone.length !== 12 || !phone.startsWith('998')) {
            showStatus("Raqamni 998XXXXXXXXX formatida kiriting!", "error");
            return;
        }

        if (isNaN(count) || count < 1 || count > 20) {
            showStatus("SMS soni 1 dan 20 gacha bo'lishi kerak
