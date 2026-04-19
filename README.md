<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SUMON'S STRATEGY AI</title>
    <style>
        body { background-color: #000; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; display: flex; flex-direction: column; justify-content: center; align-items: center; height: 100vh; margin: 0; color: white; overflow: hidden; }
        .logo-box { width: 90px; height: 90px; margin-bottom: 10px; border: 2px solid #d4af37; border-radius: 50%; padding: 3px; box-shadow: 0 0 15px #d4af37; overflow: hidden; }
        .logo-box img { width: 100%; height: 100%; object-fit: cover; }
        #login-screen { background: rgba(20, 20, 30, 0.95); padding: 25px; border-radius: 20px; text-align: center; width: 300px; border: 1.5px solid #d4af37; box-shadow: 0 0 30px rgba(212, 175, 55, 0.3); }
        input, select { width: 100%; padding: 12px; margin: 10px 0; border-radius: 8px; border: 1px solid #d4af37; background: #050510; color: white; box-sizing: border-box; outline: none; }
        .main-btn { width: 100%; padding: 12px; border-radius: 8px; border: none; background: linear-gradient(45deg, #d4af37, #f1c40f); color: black; font-weight: bold; cursor: pointer; transition: 0.3s; }
        .main-btn:hover { transform: scale(1.05); box-shadow: 0 0 15px #f1c40f; }
        #main-app { display: none; text-align: center; }
        
        /* এআই স্ফিয়ার অ্যানিমেশন */
        .ai-sphere { width: 130px; height: 130px; border-radius: 50%; background: radial-gradient(circle, #f1c40f, #d4af37, #8a6d3b); margin: 20px auto; box-shadow: 0 0 40px #d4af37; cursor: pointer; transition: 0.5s; position: relative; }
        .glow { animation: pulse 2s infinite ease-in-out; }
        @keyframes pulse { 0% { transform: scale(1); box-shadow: 0 0 20px #d4af37; } 50% { transform: scale(1.1); box-shadow: 0 0 50px #f1c40f; } 100% { transform: scale(1); box-shadow: 0 0 20px #d4af37; } }
        .listening { border: 4px solid #ff4757 !important; animation: shake 0.5s infinite !important; box-shadow: 0 0 50px #ff4757 !important; }
        @keyframes shake { 0% { transform: translate(1px, 1px) rotate(0deg); } 20% { transform: translate(-1px, -2px) rotate(-1deg); } 40% { transform: translate(-3px, 0px) rotate(1deg); } 100% { transform: translate(1px, -1px) rotate(0deg); } }
    </style>
</head>
<body>

    <div id="login-screen">
        <div class="logo-box"><img src="1000008884.jpg" alt="Logo"></div>
        <div style="color:#d4af37; font-weight:bold; font-size: 18px; margin-bottom:15px;">SUMON'S STRATEGY</div>
        <input type="text" id="uname" placeholder="আপনার নাম লিখুন">
        <select id="lang-select">
            <option value="bn-BD">বাংলা (Bengali)</option>
            <option value="en-US">English</option>
        </select>
        <button class="main-btn" onclick="start()">LOGIN</button>
    </div>

    <div id="main-app">
        <div style="background: rgba(15, 15, 25, 0.95); border-radius: 30px; padding: 25px; border: 2px solid #d4af37; width: 320px;">
            <div style="font-size: 12px; color: #d4af37; letter-spacing: 2px;">VERIFIED BY SUMON</div>
            <div class="ai-sphere glow" id="ai-sphere" onclick="startVoice()"></div>
            <div id="m-display" style="color:#f1c40f; font-size: 18px; font-weight:bold; margin-top:10px;">Market Scanning...</div>
            <div id="status-text" style="font-size:12px; color:#aaa; margin-top:5px;">বল-এ ক্লিক করে কথা বলুন</div>
            <button class="main-btn" style="margin-top:20px;" onclick="runAI()">GET REAL-TIME SIGNAL</button>
        </div>
    </div>

    <script>
        let selectedLang = 'bn-BD';
        const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
        const recognition = (SpeechRecognition) ? new SpeechRecognition() : null;

        if (recognition) {
            recognition.continuous = false;
            recognition.interimResults = false;
        }

        function speak(text) {
            window.speechSynthesis.cancel();
            const s = new SpeechSynthesisUtterance(text);
            s.lang = selectedLang;
            s.rate = 1.0;
            window.speechSynthesis.speak(s);
        }

        function start() {
            const u = document.getElementById('uname').value;
            selectedLang = document.getElementById('lang-select').value;
            if (recognition) recognition.lang = selectedLang;
            
            if(u.trim() !== "") {
                document.getElementById('login-screen').style.display='none';
                document.getElementById('main-app').style.display='block';
                let welcome = selectedLang === 'bn-BD' ? "স্বাগতম সুমন ভাই। আপনার ট্রেডিং অ্যাসিস্ট্যান্ট প্রস্তুত।" : "Welcome Sumon. Your trading assistant is ready.";
                speak(welcome);
            } else {
                alert("অনুগ্রহ করে আপনার নাম লিখুন");
            }
        }

        function startVoice() {
            if (!recognition) {
                alert("আপনার ব্রাউজার ভয়েস সাপোর্ট করে না। ক্রোম ব্যবহার করুন।");
                return;
            }
            try {
                recognition.start();
                document.getElementById('ai-sphere').classList.add('listening');
                document.getElementById('status-text').innerText = "আমি শুনছি...";
            } catch (e) {
                console.log("Recognition already started");
            }
        }

        if (recognition) {
            recognition.onresult = (event) => {
                const transcript = event.results[0][0].transcript;
                document.getElementById('m-display').innerText = transcript;
                let reply = selectedLang === 'bn-BD' ? "আপনি বললেন: " + transcript + "। আমি এটি এনালাইসিস করছি।" : "You said: " + transcript;
                speak(reply);
            };

            recognition.onend = () => {
                document.getElementById('ai-sphere').classList.remove('listening');
                document.getElementById('status-text').innerText = "বল-এ ক্লিক করে কথা বলুন";
            };
        }

        function runAI() {
            let userName = document.getElementById('uname').value;
            document.getElementById('status-text').innerText = "এনালাইসিস চলছে...";
            
            // ডামি ট্রেডিং লজিক
            const pairs = ["EUR/USD", "GBP/USD", "USD/JPY"];
            const actions = ["BUY (উপরে)", "SELL (নিচে)"];
            let res = pairs[Math.floor(Math.random()*pairs.length)] + " তে " + actions[Math.floor(Math.random()*actions.length)] + " সিগন্যাল পাওয়া গেছে।";
            
            setTimeout(() => {
                speak(userName + " ভাই, " + res);
                document.getElementById('m-display').innerText = res;
                document.getElementById('status-text').innerText = "সিগন্যাল তৈরি!";
            }, 2000);
        }
    </script>
</body>
</html>
