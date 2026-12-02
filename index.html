
<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Bangla Voice Studio</title>
<style>
body {
  font-family: sans-serif;
  background: #eef2ff;
  padding: 16px;
  color: #1e1b4b;
}
main {
  max-width: 600px;
  margin: auto;
  background: white;
  padding: 20px;
  border-radius: 18px;
}
h1 {
  text-align: center;
  color: #4338ca;
}
textarea, select {
  box-sizing: border-box;
  width: 100%;
  padding: 12px;
  margin: 10px 0;
  border: 1px solid #cbd5e1;
  border-radius: 10px;
  font-size: 16px;
}
textarea { height: 180px; }
button {
  padding: 12px;
  margin: 4px 2px;
  border: none;
  border-radius: 8px;
  background: #4338ca;
  color: white;
  font-size: 15px;
}
</style>
</head>
<body>
<main>
<h1>🎙️ বাংলা Voice Studio</h1>
<p>বাংলা গল্প এখানে লিখুন:</p>
<textarea id="story" placeholder="আপনার বাংলা গল্প লিখুন..."></textarea>

<label>বাংলা কণ্ঠ নির্বাচন করুন:</label>
<select id="voice"></select>

<p>কথার গতি: <span id="speed">0.9</span>x</p>
<input id="rate" type="range" min="0.6" max="1.3"
step="0.1" value="0.9" style="width:100%">

<br><br>
<button onclick="speak()">▶ গল্প শোনান</button>
<button onclick="speechSynthesis.pause()">⏸ Pause</button>
<button onclick="speechSynthesis.resume()">▶ Resume</button>
<button onclick="speechSynthesis.cancel()">⏹ Stop</button>

<p id="status">প্রস্তুত</p>
</main>

<script>
const voiceBox = document.getElementById("voice");
let voices = [];

function loadVoices() {
  voices = speechSynthesis.getVoices();
  voiceBox.innerHTML = "";

  const bn = voices.filter(v =>
    /^bn([-_]|$)/i.test(v.lang)
  );

  if (bn.length === 0) {
    voiceBox.add(new Option(
      "বাংলা কণ্ঠ পাওয়া যায়নি", ""
    ));
    return;
  }

  bn.forEach(v => {
    voiceBox.add(new Option(v.name, v.name));
  });
}

function speak() {
  const text = document.getElementById("story").value.trim();

  if (!text) {
    document.getElementById("status").textContent =
      "আগে বাংলা গল্প লিখুন!";
    return;
  }

  const voice = voices.find(v =>
    v.name === voiceBox.value
  );

  if (!voice) {
    document.getElementById("status").textContent =
      "বাংলা Voice ইনস্টল আছে কি না পরীক্ষা করুন।";
    return;
  }

  speechSynthesis.cancel();

  const msg = new SpeechSynthesisUtterance(text);
  msg.voice = voice;
  msg.lang = voice.lang;
  msg.rate = Number(document.getElementById("rate").value);
  msg.pitch = 0.9;

  msg.onstart = () => {
    document.getElementById("status").textContent =
      "গল্প চলছে...";
  };

  msg.onend = () => {
    document.getElementById("status").textContent =
      "গল্প শেষ হয়েছে।";
  };

  speechSynthesis.speak(msg);
}

document.getElementById("rate").oninput = function() {
  document.getElementById("speed").textContent = this.value;
};

if ("speechSynthesis" in window) {
  loadVoices();
  speechSynthesis.onvoiceschanged = loadVoices;
} else {
  document.getElementById("status").textContent =
    "এই ব্রাউজারে Text-to-Speech সমর্থিত নয়।";
}
</script>
</body>
</html>
