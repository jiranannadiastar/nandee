<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ระบบเลือกตัวแทนนักเรียน</title>
    <style>
* { margin: 0; padding: 0; box-sizing: border-box; }
body {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 20px;
}
.container {
    background: white;
    border-radius: 15px;
    box-shadow: 0 10px 40px rgba(0,0,0,0.3);
    padding: 30px;
    max-width: 600px;
    width: 100%;
}
h1 { color: #333; text-align: center; margin-bottom: 30px; font-size: 28px; }
.tab-buttons {
    display: flex; gap: 10px; margin-bottom: 20px;
    justify-content: center; flex-wrap: wrap;
}
.tab-btn {
    padding: 10px 20px; background: #667eea; color: white;
    border: none; border-radius: 5px; cursor: pointer;
    font-size: 14px; transition: all 0.3s ease;
}
.tab-btn.active { background: #764ba2; transform: scale(1.05); }
.tab-btn:hover { background: #764ba2; }
.tab-content { display: none; }
.tab-content.active { display: block; }
.form-group { margin-bottom: 20px; }
label { display: block; margin-bottom: 8px; color: #333; font-weight: 600; font-size: 14px; }
input[type="text"], input[type="password"] {
    width: 100%; padding: 12px; border: 2px solid #ddd;
    border-radius: 5px; font-size: 14px; transition: border-color 0.3s ease;
}
input[type="text"]:focus, input[type="password"]:focus {
    outline: none; border-color: #667eea;
}
.timer-display {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white; padding: 20px; border-radius: 10px;
    text-align: center; margin-bottom: 20px;
    font-size: 32px; font-weight: bold;
}
.vote-button {
    width: 100%; padding: 15px; background: #667eea; color: white;
    border: none; border-radius: 5px; font-size: 16px;
    font-weight: 600; cursor: pointer; transition: all 0.3s ease; margin-bottom: 10px;
}
.vote-button:hover:not(:disabled) {
    background: #764ba2; transform: translateY(-2px);
    box-shadow: 0 5px 15px rgba(118,75,162,0.3);
}
.vote-button:disabled { background: #ccc; cursor: not-allowed; }
.success-message {
    background: #4CAF50; color: white; padding: 15px;
    border-radius: 5px; margin-top: 15px; text-align: center; display: none;
}
.success-message.show { display: block; }
.admin-section {
    background: #f5f5f5; padding: 20px; border-radius: 10px;
    margin-top: 30px; border: 2px solid #ddd;
}
.admin-title { color: #333; font-weight: 600; margin-bottom: 15px; font-size: 16px; }
.qr-section {
    text-align: center; padding: 20px;
    background: #f9f9f9; border-radius: 10px; margin-bottom: 20px;
}
#qrcode { display: inline-block; padding: 10px; background: white; border-radius: 5px; }
.close-vote-btn {
    width: 100%; padding: 15px; background: #d32f2f; color: white;
    border: none; border-radius: 5px; font-size: 16px;
    font-weight: 600; cursor: pointer; transition: all 0.3s ease; margin-bottom: 10px;
}
.close-vote-btn:hover { background: #b71c1c; }
.reset-btn {
    width: 100%; padding: 12px; background: #ff9800; color: white;
    border: none; border-radius: 5px; font-size: 15px;
    font-weight: 600; cursor: pointer; transition: all 0.3s ease;
}
.reset-btn:hover { background: #e65100; }
.results-table { width: 100%; border-collapse: collapse; margin-top: 20px; }
.results-table th, .results-table td {
    border: 1px solid #ddd; padding: 12px; text-align: left;
}
.results-table th { background: #667eea; color: white; font-weight: 600; }
.results-table tr:nth-child(even) { background: #f9f9f9; }
.winner-badge {
    display: inline-block; background: #FFD700; color: #333;
    padding: 5px 10px; border-radius: 20px; font-size: 12px;
    font-weight: 600; margin-left: 10px;
}
.no-data { text-align: center; color: #999; padding: 30px; font-size: 16px; }
.position-title {
    font-size: 20px; font-weight: bold; color: #667eea;
    margin-bottom: 10px; text-align: center;
}
.voting-disabled {
    background: #fff3cd !important; border: 2px solid #ff9800 !important;
    padding: 20px; border-radius: 10px; text-align: center;
    color: #856404; font-weight: 600; margin: 20px 0;
}
.progress-bar-wrap {
    background: #eee; border-radius: 10px; margin-top: 5px; height: 12px;
}
.progress-bar {
    height: 12px; border-radius: 10px;
    background: linear-gradient(90deg, #667eea, #764ba2);
    transition: width 0.4s;
}
    </style>
</head>
<body>
<div class="container">
    <h1>🗳️ ระบบเลือกตัวแทนนักเรียน</h1>
    <div class="tab-buttons">
        <button class="tab-btn active" data-tab="voting">📋 การโหวต</button>
        <button class="tab-btn" data-tab="results">📊 ผลลัพธ์</button>
        <button class="tab-btn" data-tab="admin">⚙️ ผู้ดูแลระบบ</button>
    </div>

    <!-- Voting Tab -->
    <div id="voting" class="tab-content active">
        <div class="timer-display">
            <div id="timer">05:00</div>
            <div style="font-size:14px;margin-top:10px;">เวลาในการโหวต</div>
        </div>
        <div id="voting-closed-message" class="voting-disabled" style="display:none;">🔒 การโหวตได้ปิดลงแล้ว</div>

        <div id="president-section">
            <div class="position-title">👑 ประธานนักเรียน</div>
            <div class="form-group">
                <label>ชื่อผู้ที่ต้องการเลือก:</label>
                <input type="text" id="president-name" placeholder="กรอกชื่อ..." maxlength="50">
            </div>
            <button class="vote-button" onclick="voteFor('president')">โหวตประธานนักเรียน</button>
            <div class="success-message" id="president-success">✓ โหวตสำเร็จ!</div>
        </div>

        <hr style="margin:30px 0;border:none;border-top:2px solid #ddd;">

        <div id="vicepresident-section">
            <div class="position-title">🎖️ รองประธานนักเรียน</div>
            <div class="form-group">
                <label>ชื่อผู้ที่ต้องการเลือก:</label>
                <input type="text" id="vicepresident-name" placeholder="กรอกชื่อ..." maxlength="50">
            </div>
            <button class="vote-button" onclick="voteFor('vicepresident')">โหวตรองประธานนักเรียน</button>
            <div class="success-message" id="vicepresident-success">✓ โหวตสำเร็จ!</div>
        </div>

        <hr style="margin:30px 0;border:none;border-top:2px solid #ddd;">

        <div id="treasurer-section">
            <div class="position-title">💰 เหรัญญิก</div>
            <div class="form-group">
                <label>ชื่อผู้ที่ต้องการเลือก:</label>
                <input type="text" id="treasurer-name" placeholder="กรอกชื่อ..." maxlength="50">
            </div>
            <button class="vote-button" onclick="voteFor('treasurer')">โหวตเหรัญญิก</button>
            <div class="success-message" id="treasurer-success">✓ โหวตสำเร็จ!</div>
        </div>
    </div>

    <!-- Results Tab -->
    <div id="results" class="tab-content">
        <h2 style="margin-bottom:20px;color:#333;">📊 ผลการโหวต</h2>
        <div id="results-display"></div>
    </div>

    <!-- Admin Tab -->
    <div id="admin" class="tab-content">
        <div class="admin-section">
            <div class="admin-title">🔐 ส่วนผู้ดูแลระบบ</div>
            <div class="qr-section">
                <p style="margin-bottom:10px;color:#666;">สแกน QR Code เพื่อเข้าสู่ระบบโหวต</p>
                <div id="qrcode"></div>
                <p style="margin-top:10px;font-size:12px;color:#999;">
                    Link: <span id="qr-url" style="word-break:break-all;background:#f0f0f0;padding:5px;">loading...</span>
                </p>
            </div>
            <div class="form-group">
                <label>รหัสผ่านผู้ดูแลระบบ:</label>
                <input type="password" id="admin-password" placeholder="กรอกรหัสผ่าน...">
            </div>
            <button class="close-vote-btn" onclick="closeVoting()">🔒 ปิดการโหวต</button>
            <button class="reset-btn" onclick="resetSystem()">🔄 รีเซ็ตระบบ</button>
            <div style="margin-top:20px;padding-top:20px;border-top:1px solid #ddd;">
                <div class="admin-title">📈 สถิติการโหวต</div>
                <p>รวมการโหวตทั้งหมด: <strong id="total-votes">0</strong></p>
                <p>สถานะ: <strong id="voting-status" style="color:#4CAF50;">🟢 เปิด</strong></p>
            </div>
        </div>
    </div>
</div>

<script>
// โหลด QRCode library
const script = document.createElement('script');
script.src = 'https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js';
script.onload = initializeQRCode;
document.head.appendChild(script);

const ADMIN_PASSWORD = "thaiteasongtea";
const DEFAULT_TIMER = 5 * 60;

let voteData = { president: {}, vicepresident: {}, treasurer: {} };
let votingActive = true;
let timeRemaining = DEFAULT_TIMER;
let timerInterval = null;

document.addEventListener('DOMContentLoaded', function () {
    loadVoteData();
    loadTimerState();
    startTimer();
    setupTabNavigation();
    updateAdminStats();
});

function initializeQRCode() {
    const currentURL = window.location.href;
    const qrElement = document.getElementById('qrcode');
    if (!qrElement) return;
    qrElement.innerHTML = '';
    new QRCode(qrElement, {
        text: currentURL, width: 200, height: 200,
        colorDark: "#000000", colorLight: "#ffffff",
        correctLevel: QRCode.CorrectLevel.H
    });
    document.getElementById('qr-url').textContent = currentURL;
}

function setupTabNavigation() {
    document.querySelectorAll('.tab-btn').forEach(btn => {
        btn.addEventListener('click', function () {
            switchTab(this.getAttribute('data-tab'));
        });
    });
}

function switchTab(tabName) {
    document.querySelectorAll('.tab-content').forEach(t => t.classList.remove('active'));
    document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
    document.getElementById(tabName).classList.add('active');
    document.querySelector(`[data-tab="${tabName}"]`).classList.add('active');
    if (tabName === 'results') displayResults();
}

function loadTimerState() {
    const closed = localStorage.getItem('votingClosed');
    if (closed === 'true') {
        votingActive = false; timeRemaining = 0; disableVoting(); return;
    }
    const saved = localStorage.getItem('timerEnd');
    if (saved) {
        const remaining = Math.floor((parseInt(saved) - Date.now()) / 1000);
        timeRemaining = remaining > 0 ? remaining : 0;
    } else {
        timeRemaining = DEFAULT_TIMER;
        localStorage.setItem('timerEnd', Date.now() + DEFAULT_TIMER * 1000);
    }
}

function startTimer() {
    updateTimerDisplay();
    if (!votingActive || timeRemaining <= 0) { disableVoting(); return; }
    if (timerInterval) clearInterval(timerInterval);
    timerInterval = setInterval(function () {
        timeRemaining--;
        updateTimerDisplay();
        if (timeRemaining <= 0) {
            clearInterval(timerInterval);
            votingActive = false;
            disableVoting();
        }
    }, 1000);
}

function updateTimerDisplay() {
    const m = Math.floor(timeRemaining / 60);
    const s = timeRemaining % 60;
    document.getElementById('timer').textContent =
        String(m).padStart(2, '0') + ':' + String(s).padStart(2, '0');
    if (timeRemaining <= 60)
        document.querySelector('.timer-display').style.background =
            'linear-gradient(135deg, #ff6b6b 0%, #c92a2a 100%)';
}

function voteFor(position) {
    if (!votingActive) { alert('❌ การโหวตได้ปิดแล้ว'); return; }
    const nameInput = document.getElementById(position + '-name');
    const name = nameInput.value.trim();
    if (!name) { alert('⚠️ กรุณากรอกชื่อ'); return; }
    if (!voteData[position][name]) voteData[position][name] = 0;
    voteData[position][name]++;
    saveVoteData();
    showSuccessMessage(position);
    nameInput.value = '';
    updateAdminStats();
}

function showSuccessMessage(position) {
    const el = document.getElementById(position + '-success');
    el.classList.add('show');
    setTimeout(() => el.classList.remove('show'), 2000);
}

function closeVoting() {
    const pwd = document.getElementById('admin-password').value;
    if (pwd !== ADMIN_PASSWORD) { alert('❌ รหัสผ่านไม่ถูกต้อง'); return; }
    votingActive = false;
    clearInterval(timerInterval);
    localStorage.setItem('votingClosed', 'true');
    disableVoting();
    switchTab('results');
    alert('✅ ปิดการโหวตสำเร็จ');
}

function disableVoting() {
    document.getElementById('voting-closed-message').style.display = 'block';
    document.querySelectorAll('.vote-button').forEach(b => b.disabled = true);
    document.querySelectorAll('input[type="text"]').forEach(i => i.disabled = true);
    const s = document.getElementById('voting-status');
    if (s) { s.textContent = '🔴 ปิด'; s.style.color = '#d32f2f'; }
}

function displayResults() {
    const positions = [
        { key: 'president', name: '👑 ประธานนักเรียน' },
        { key: 'vicepresident', name: '🎖️ รองประธานนักเรียน' },
        { key: 'treasurer', name: '💰 เหรัญญิก' }
    ];
    let html = '';
    positions.forEach(pos => {
        const votes = voteData[pos.key];
        if (!Object.keys(votes).length) {
            html += `<div style="margin-bottom:30px;">
                <h3 style="color:#667eea;margin-bottom:10px;">${pos.name}</h3>
                <div class="no-data">ยังไม่มีการโหวตสำหรับตำแหน่งนี้</div></div>`;
        } else {
            const total = Object.values(votes).reduce((a, b) => a + b, 0);
            const sorted = Object.entries(votes).sort((a, b) => b[1] - a[1]);
            const [winner, maxVotes] = sorted[0];
            html += `<div style="margin-bottom:30px;">
                <h3 style="color:#667eea;margin-bottom:15px;">${pos.name}</h3>
                <div style="background:#f0f7ff;padding:15px;border-radius:8px;border-left:4px solid #667eea;margin-bottom:10px;">
                    <div style="font-size:18px;font-weight:bold;color:#333;">
                        👤 ${winner} <span class="winner-badge">ได้รับเลือก</span>
                    </div>
                    <div style="color:#667eea;font-size:16px;font-weight:600;">🗳️ ${maxVotes} คะแนน</div>
                </div>
                <table class="results-table"><thead>
                    <tr><th>อันดับ</th><th>ชื่อ</th><th>คะแนน</th><th>สัดส่วน</th></tr>
                </thead><tbody>
                ${sorted.map(([name, count], i) => `
                    <tr>
                        <td><strong>${i + 1}</strong></td>
                        <td>${name}</td>
                        <td><strong>${count}</strong></td>
                        <td>
                            <div class="progress-bar-wrap">
                                <div class="progress-bar" style="width:${Math.round(count/total*100)}%"></div>
                            </div>
                            ${Math.round(count/total*100)}%
                        </td>
                    </tr>`).join('')}
                </tbody></table></div>`;
        }
    });
    document.getElementById('results-display').innerHTML = html;
}

function saveVoteData() { localStorage.setItem('voteData', JSON.stringify(voteData)); }
function loadVoteData() {
    const saved = localStorage.getItem('voteData');
    if (saved) voteData = JSON.parse(saved);
}
function updateAdminStats() {
    let total = 0;
    Object.values(voteData).forEach(p => Object.values(p).forEach(c => total += c));
    const el = document.getElementById('total-votes');
    if (el) el.textContent = total;
}
function resetSystem() {
    const pwd = document.getElementById('admin-password').value;
    if (pwd !== ADMIN_PASSWORD) { alert('❌ กรุณากรอกรหัสผ่านก่อนรีเซ็ต'); return; }
    if (!confirm('⚠️ รีเซ็ตระบบ? ข้อมูลจะถูกลบทั้งหมด')) return;
    localStorage.clear();
    voteData = { president: {}, vicepresident: {}, treasurer: {} };
    votingActive = true;
    timeRemaining = DEFAULT_TIMER;
    localStorage.setItem('timerEnd', Date.now() + DEFAULT_TIMER * 1000);
    document.getElementById('voting-closed-message').style.display = 'none';
    document.querySelectorAll('.vote-button').forEach(b => b.disabled = false);
    document.querySelectorAll('input[type="text"]').forEach(i => i.disabled = false);
    document.querySelector('.timer-display').style.background =
        'linear-gradient(135deg, #667eea 0%, #764ba2 100%)';
    const s = document.getElementById('voting-status');
    s.textContent = '🟢 เปิด'; s.style.color = '#4CAF50';
    startTimer(); updateAdminStats();
    alert('✅ รีเซ็ตสำเร็จ');
}
</script>
</body>
</html>
