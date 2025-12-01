<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Illumivein</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<style>
body {font-family: Arial; margin:0; background:#f4f6fa;}
header {background:#0044aa; padding:20px; text-align:center; color:white;}
nav {display:flex; background:#033;}
nav a {padding:14px 20px; color:white; text-decoration:none; flex:1; text-align:center;}
nav a:hover {background:#055;}
section {padding:20px; display:none;}
section.active {display:block;}
.card {background:white; padding:15px; margin-bottom:15px; border-radius:8px; box-shadow:0 2px 5px rgba(0,0,0,0.1);}
button {background:#0077ff; color:white; padding:10px 15px; border:none; border-radius:6px; cursor:pointer;}
button:hover {background:#005dcc;}
input, select {padding:10px; width:100%; margin-top:8px;}
</style>
</head>
<body>

<header>
    <h1>Angiology Learning & Sensor Dashboard</h1>
</header>

<nav>
    <a href="#" onclick="showSection('learn')">Learning Materials</a>
    <a href="#" onclick="showSection('quiz')">Questionnaires</a>
    <a href="#" onclick="showSection('sensors')">Sensor Data</a>
</nav>

<section id="learn" class="active">
    <div class="card">
        <h2>Introduction to Angiology</h2>
        <p>Angiology is the medical specialty focusing on blood vessels, lymphatic vessels, and circulation.</p>
    </div>
    <div class="card">
        <h2>Key Topics</h2>
        <ul>
            <li>Arterial and Venous Anatomy</li>
            <li>Blood Flow and Hemodynamics</li>
            <li>Vascular Diseases</li>
            <li>Diagnostic Tools</li>
            <li>Treatment Approaches</li>
        </ul>
    </div>
</section>

<section id="quiz">
    <div class="card">
        <h2>Angiology Knowledge Quiz</h2>
        <label>1. What vessel carries oxygenated blood away from the heart?</label>
        <select id="q1"><option value="">Choose…</option><option value="Arteries">Arteries</option><option value="Veins">Veins</option></select><br><br>
        <label>2. What condition is caused by blood clots?</label>
        <select id="q2"><option value="">Choose…</option><option value="Thrombosis">Thrombosis</option><option value="Hypertension">Hypertension</option></select><br><br>
        <button onclick="gradeQuiz()">Submit Answers</button>
        <p id="quizResult"></p>
    </div>
</section>

<section id="sensors">
    <div class="card">
        <h2>Connect to Sensors</h2>
        <button onclick="connectBluetooth()">Connect via Bluetooth</button>
        <button onclick="connectWifi()">Connect via Wi-Fi</button>
        <p id="connectionStatus"></p>
    </div>
    <div class="card">
        <h2>Sensor Data</h2>
        <p><strong>Pulse:</strong> <span id="pulse">--</span> bpm</p>
        <p><strong>Temperature:</strong> <span id="temp">--</span> °C</p>
        <p><strong>Hydration Level:</strong> <span id="hydration">--</span>%</p>
        <p><strong>Camera Analysis:</strong> <span id="camera">--</span></p>
        <button onclick="simulateCamera()">Run Camera Processor</button>
    </div>
</section>

<script>
function showSection(id){document.querySelectorAll("section").forEach(s=>s.classList.remove("active"));document.getElementById(id).classList.add("active");}
function gradeQuiz(){let s=0;if(q1.value==="Arteries")s++;if(q2.value==="Thrombosis")s++;quizResult.innerText="Score: "+s+"/2";}
async function connectBluetooth(){try{const d=await navigator.bluetooth.requestDevice({acceptAllDevices:true,optionalServices:['battery_service']});connectionStatus.innerText="Bluetooth Connected: "+d.name;pulse.innerText="72";temp.innerText="36.5";hydration.innerText="58";}catch(e){connectionStatus.innerText="Bluetooth Error: "+e;}}
function connectWifi(){connectionStatus.innerText="Connected via Wi-Fi (simulation).";pulse.innerText="75";temp.innerText="36.8";hydration.innerText="55";}
function simulateCamera(){camera.innerText="Skin perfusion normal (simulated).";}
</script>

</body>
</html>
