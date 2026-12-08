# Muzika
🔞❌No entering for the age below 18❌🔞

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Nyasha | Clock</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    background: #080b14;
    color: white;
    font-family: Arial, sans-serif;
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 20px;
}

.container {
    width: 100%;
    max-width: 500px;
    background: #111827;
    border: 1px solid #263247;
    border-radius: 25px;
    padding: 30px;
    box-shadow: 0 20px 60px rgba(0,0,0,0.5);
}

header {
    text-align: center;
    margin-bottom: 30px;
}

header h1 {
    color: #38bdf8;
    font-size: 35px;
    letter-spacing: 2px;
}

header p {
    color: #94a3b8;
    margin-top: 8px;
}

.clock-box {
    text-align: center;
    background: #080b14;
    padding: 30px 15px;
    border-radius: 20px;
    border: 1px solid #263247;
    margin-bottom: 25px;
}

#time {
    font-size: 55px;
    font-weight: bold;
    color: #38bdf8;
    letter-spacing: 2px;
}

#date {
    color: #94a3b8;
    margin-top: 12px;
    font-size: 15px;
}

.section-title {
    font-size: 20px;
    margin-bottom: 15px;
    color: #e2e8f0;
}

.alarm-inputs {
    display: flex;
    gap: 10px;
    margin-bottom: 15px;
}

input, select {
    background: #080b14;
    color: white;
    border: 1px solid #334155;
    border-radius: 10px;
    padding: 14px;
    font-size: 16px;
    outline: none;
}

input {
    width: 100%;
}

input:focus, select:focus {
    border-color: #38bdf8;
}

button {
    border: none;
    border-radius: 10px;
    padding: 14px;
    font-size: 16px;
    cursor: pointer;
    transition: 0.2s;
}

button:hover {
    transform: translateY(-2px);
    opacity: 0.9;
}

#setAlarm {
    width: 100%;
    background: #0284c7;
    color: white;
    font-weight: bold;
}

#stopAlarm {
    width: 100%;
    background: #dc2626;
    color: white;
    margin-top: 12px;
    display: none;
}

.alarm-list {
    margin-top: 25px;
}

.alarm-item {
    display: flex;
    justify-content: space-between;
    align-items: center;
    background: #080b14;
    border: 1px solid #263247;
    padding: 15px;
    border-radius: 12px;
    margin-bottom: 10px;
}

.alarm-time {
    font-size: 20px;
    color: #38bdf8;
    font-weight: bold;
}

.delete-btn {
    background: #7f1d1d;
    color: white;
    padding: 9px 12px;
    font-size: 13px;
}

#status {
    text-align: center;
    color: #94a3b8;
    margin-top: 15px;
    font-size: 14px;
}

footer {
    text-align: center;
    color: #64748b;
    font-size: 12px;
    margin-top: 25px;
}

@media (max-width: 400px) {
    #time {
        font-size: 42px;
    }

    .container {
        padding: 20px;
    }
}
</style>
</head>

<body>

<div class="container">

    <header>
        <h1>Nyasha</h1>
        <p>Clock • Your time, your world</p>
    </header>

    <div class="clock-box">
        <div id="time">00:00:00</div>
        <div id="date">Loading date...</div>
    </div>

    <h2 class="section-title">Set an Alarm</h2>

    <div class="alarm-inputs">
        <input type="time" id="alarmTime" required>
    </div>

    <button id="setAlarm">+ Set Alarm</button>

    <div class="alarm-list">
        <h2 class="section-title">Your Alarms</h2>
        <div id="alarms"></div>
    </div>

    <button id="stopAlarm">Stop Alarm</button>

    <div id="status">No active alarm ringing.</div>

    <footer>
        Nyasha Clock © 2026
    </footer>

</div>

<script>
const timeDisplay = document.getElementById("time");
const dateDisplay = document.getElementById("date");
const alarmInput = document.getElementById("alarmTime");
const alarmsContainer = document.getElementById("alarms");
const statusDisplay = document.getElementById("status");
const stopButton = document.getElementById("stopAlarm");

let alarms = [];
let ringing = false;
let audioContext = null;
let alarmInterval = null;

// Display live time
function updateClock() {
    const now = new Date();

    timeDisplay.textContent = now.toLocaleTimeString(
        "en-GB",
        {
            hour: "2-digit",
            minute: "2-digit",
            second: "2-digit"
        }
    );

    dateDisplay.textContent = now.toLocaleDateString(
        "en-GB",
        {
            weekday: "long",
            day: "numeric",
            month: "long",
            year: "numeric"
        }
    );

    checkAlarms(now);
}

setInterval(updateClock, 1000);
updateClock();

// Set a new alarm
document.getElementById("setAlarm").addEventListener("click", function() {
    const selectedTime = alarmInput.value;

    if (!selectedTime) {
        alert("Please select an alarm time.");
        return;
    }

    const alarm = {
        id: Date.now(),
        time: selectedTime,
        triggered: false
    };

    alarms.push(alarm);

    renderAlarms();

    statusDisplay.textContent = "Alarm set for " + selectedTime;
    alarmInput.value = "";
});

// Display alarms
function renderAlarms() {
    alarmsContainer.innerHTML = "";

    if (alarms.length === 0) {
        alarmsContainer.innerHTML =
            '<p style="color:#64748b;">No alarms set.</p>';
        return;
    }

    alarms.forEach(function(alarm) {
        const item = document.createElement("div");
        item.className = "alarm-item";

        const time = document.createElement("span");
        time.className = "alarm-time";
        time.textContent = alarm.time;

        const deleteButton = document.createElement("button");
        deleteButton.className = "delete-btn";
        deleteButton.textContent = "Delete";

        deleteButton.addEventListener("click", function() {
            alarms = alarms.filter(function(a) {
                return a.id !== alarm.id;
            });

            renderAlarms();
            statusDisplay.textContent = "Alarm deleted.";
        });

        item.appendChild(time);
        item.appendChild(deleteButton);

        alarmsContainer.appendChild(item);
    });
}

// Check whether an alarm should ring
function checkAlarms(now) {
    const currentTime =
        String(now.getHours()).padStart(2, "0") + ":" +
        String(now.getMinutes()).padStart(2, "0");

    alarms.forEach(function(alarm) {
        if (alarm.time === currentTime && !alarm.triggered) {
            alarm.triggered = true;
            startAlarm();
        }
    });
}

// Play alarm sound
function startAlarm() {
    if (ringing) return;

    ringing = true;
    stopButton.style.display = "block";
    statusDisplay.textContent = "⏰ ALARM! Wake up!";

    try {
        audioContext = new (
            window.AudioContext ||
            window.webkitAudioContext
        )();

        alarmInterval = setInterval(function() {
            playBeep();
        }, 700);

        playBeep();
    } catch (error) {
        alert("Alarm! Your set time has arrived.");
    }
}

function playBeep() {
    if (!audioContext) return;

    const oscillator = audioContext.createOscillator();
    const gain = audioContext.createGain();

    oscillator.type = "sine";
    oscillator.frequency.value = 880;

    gain.gain.setValueAtTime(
        0.3,
        audioContext.currentTime
    );

    oscillator.connect(gain);
    gain.connect(audioContext.destination);

    oscillator.start();
    oscillator.stop(audioContext.currentTime + 0.3);
}

// Stop alarm
stopButton.addEventListener("click", function() {
    ringing = false;

    if (alarmInterval) {
        clearInterval(alarmInterval);
        alarmInterval = null;
    }

    if (audioContext) {
        audioContext.close();
        audioContext = null;
    }

    stopButton.style.display = "none";
    statusDisplay.textContent = "Alarm stopped.";
});

// Initial display
renderAlarms();
</script>

</body>
</html>
