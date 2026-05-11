<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>르노코리아 청주대리점 고객 이벤트</title>

<!-- 카카오톡 미리보기 -->
<meta property="og:title" content="🎉 르노코리아 청주대리점 고객 이벤트">
<meta property="og:description" content="사다리 게임 참여하고 선물 받아가세요 🚗🎁">
<meta property="og:image" content="https://images.unsplash.com/photo-1503376780353-7e6692767b70?q=80&w=1200&auto=format&fit=crop">
<meta property="og:url" content="https://your-site.netlify.app">

<style>
body {
    margin: 0;
    padding: 0;
    font-family: 'Pretendard', sans-serif;
    background: linear-gradient(180deg, #111 0%, #222 100%);
    color: white;
    text-align: center;
}

.header {
    padding: 30px 20px 10px;
}

.logo {
    font-size: 32px;
    font-weight: bold;
    color: #ffd000;
}

.sub {
    margin-top: 10px;
    font-size: 18px;
    color: #ddd;
}

.event-box {
    background: white;
    color: #111;
    width: 95%;
    max-width: 430px;
    margin: 20px auto;
    border-radius: 20px;
    padding: 25px 15px 40px;
    box-shadow: 0 10px 30px rgba(0,0,0,0.4);
}

.title {
    font-size: 28px;
    font-weight: bold;
    margin-bottom: 10px;
}

.desc {
    color: #666;
    margin-bottom: 20px;
}

.player-buttons {
    margin-bottom: 15px;
}

.player-buttons button {
    width: 70px;
    height: 70px;
    border-radius: 50%;
    border: none;
    margin: 5px;
    font-size: 22px;
    font-weight: bold;
    cursor: pointer;
    background: #111;
    color: white;
    transition: 0.2s;
}

.player-buttons button:hover {
    background: #ffd000;
    color: black;
    transform: scale(1.05);
}

canvas {
    background: #fafafa;
    border-radius: 10px;
    margin-top: 10px;
}

#result {
    margin-top: 25px;
    font-size: 30px;
    font-weight: bold;
    color: #e91e63;
    min-height: 40px;
}

.gift-list {
    margin-top: 30px;
    text-align: left;
    background: #f5f5f5;
    padding: 15px;
    border-radius: 12px;
}

.gift-list h3 {
    margin-top: 0;
}

.footer {
    margin-top: 20px;
    color: #999;
    font-size: 13px;
}

.admin {
    display:none;
}
</style>
</head>
<body>

<div class="header">
    <div class="logo">RENAULT KOREA</div>
    <div class="sub">청주대리점 고객 감사 이벤트</div>
</div>

<div class="event-box">

    <div class="title">🪜 럭키 사다리 게임</div>
    <div class="desc">
        번호를 선택하고 경품에 도전하세요!
    </div>

    <div class="player-buttons">
        <button onclick="start(0)">1</button>
        <button onclick="start(1)">2</button>
        <button onclick="start(2)">3</button>
        <button onclick="start(3)">4</button>
    </div>

    <canvas id="ladder" width="320" height="420"></canvas>

    <div id="result"></div>

    <div class="gift-list">
        <h3>🎁 이벤트 경품</h3>
        <p>🥇 1등 : 엔진오일 교환권</p>
        <p>☕ 스타벅스 커피 쿠폰</p>
        <p>🍔 햄버거 세트 쿠폰</p>
        <p>🎉 르노코리아 기념품</p>
        <p>😆 다음 기회에!</p>
    </div>

    <div class="footer">
        르노코리아 청주대리점 고객 감사 이벤트
    </div>

</div>

<script>
const cols = 4;
const rows = 8;

const canvas = document.getElementById('ladder');
const ctx = canvas.getContext('2d');

const startY = 20;
const endY = 380;
const spacingX = 80;
const spacingY = 40;

// 사다리 랜덤 생성
let lines = [];

for(let r=0; r<rows; r++){
    for(let c=0; c<cols-1; c++){
        if(Math.random() < 0.5){
            lines.push({r,c});
        }
    }
}

// 관리자 설정값 불러오기
let rewards = JSON.parse(localStorage.getItem('rewards')) || [
    '🥇 엔진오일 교환권 당첨!',
    '☕ 스타벅스 커피 쿠폰!',
    '🍔 햄버거 세트 쿠폰!',
    '🎁 르노코리아 기념품!',
    '😆 다음 기회에!'
];

let probs = JSON.parse(localStorage.getItem('probs')) || [5, 25, 25, 30, 15];

// 관리자 패널 생성
const adminHTML = `
<div style="margin-top:30px;padding:20px;background:#f5f5f5;border-radius:15px;text-align:left;">
<h3>⚙️ 관리자 경품 설정</h3>

<div>
경품명:<br>
<input id="r0" style="width:95%;margin:5px 0;padding:8px;">
<input id="r1" style="width:95%;margin:5px 0;padding:8px;">
<input id="r2" style="width:95%;margin:5px 0;padding:8px;">
<input id="r3" style="width:95%;margin:5px 0;padding:8px;">
<input id="r4" style="width:95%;margin:5px 0;padding:8px;">
</div>

<div style="margin-top:15px;">
당첨확률(%):<br>
<input id="p0" type="number" style="width:95%;margin:5px 0;padding:8px;">
<input id="p1" type="number" style="width:95%;margin:5px 0;padding:8px;">
<input id="p2" type="number" style="width:95%;margin:5px 0;padding:8px;">
<input id="p3" type="number" style="width:95%;margin:5px 0;padding:8px;">
<input id="p4" type="number" style="width:95%;margin:5px 0;padding:8px;">
</div>

<button onclick="saveSettings()" style="margin-top:15px;padding:10px 20px;background:#111;color:white;border:none;border-radius:10px;cursor:pointer;">저장하기</button>
</div>
`;

document.querySelector('.gift-list').insertAdjacentHTML('afterend', adminHTML);

// 입력값 표시
for(let i=0;i<5;i++) {
    document.getElementById('r'+i).value = rewards[i];
    document.getElementById('p'+i).value = probs[i];
}

// 설정 저장
function saveSettings(){

    for(let i=0;i<5;i++){
        rewards[i] = document.getElementById('r'+i).value;
        probs[i] = parseInt(document.getElementById('p'+i).value) || 0;
    }

    localStorage.setItem('rewards', JSON.stringify(rewards));
    localStorage.setItem('probs', JSON.stringify(probs));

    alert('경품 및 확률 저장 완료!');
}

// 확률 선택
function pickResult(){
    let total = probs.reduce((a,b)=>a+b,0);

    let rand = Math.random() * total;
    let sum = 0;

    for(let i=0; i<probs.length; i++){
        sum += probs[i];

        if(rand < sum){
            return i;
        }
    }

    return 0;
}

// 사다리 그리기
function draw(selected=-1){

    ctx.clearRect(0,0,canvas.width,canvas.height);

    // 세로줄
    for(let c=0; c<cols; c++){

        let x = 40 + c*spacingX;

        ctx.beginPath();
        ctx.moveTo(x,startY);
        ctx.lineTo(x,endY);
        ctx.strokeStyle = '#111';
        ctx.lineWidth = 3;
        ctx.stroke();
    }

    // 가로줄
    lines.forEach(line=>{

        let y = startY + (line.r+1)*spacingY;

        let x1 = 40 + line.c*spacingX;
        let x2 = 40 + (line.c+1)*spacingX;

        ctx.beginPath();
        ctx.moveTo(x1,y);
        ctx.lineTo(x2,y);
        ctx.strokeStyle = '#ffcc00';
        ctx.lineWidth = 4;
        ctx.stroke();
    });

    // 선택 표시
    if(selected >= 0){

        let x = 40 + selected*spacingX;

        ctx.beginPath();
        ctx.moveTo(x,startY);
        ctx.lineTo(x,endY);
        ctx.strokeStyle = 'red';
        ctx.lineWidth = 5;
        ctx.stroke();
    }
}

// 게임 시작
function start(player){

    draw(player);

    const resultIndex = pickResult();

    const resultText = rewards[resultIndex];

    document.getElementById('result').innerHTML = resultText;

    // 진동 효과(모바일)
    if(navigator.vibrate){
        navigator.vibrate(200);
    }
}

// 최초 실행
draw();
</script>

</body>
</html>
