
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Surat Kecil Untukmu ♡</title>

<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,500;0,600;1,500&family=DM+Sans:wght@400;500;600&display=swap" rel="stylesheet">

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'DM Sans', sans-serif;
  background: #fff3f2;
  color: #875c66;
  overflow-x: hidden;
}

.screen {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 25px;
  background: linear-gradient(140deg,#fff0ef,#fff9ee);
}

.card {
  width: 100%;
  max-width: 440px;
  background: #ffffffdf;
  border: 1px solid #f4d7d8;
  border-radius: 25px;
  padding: 35px 27px;
  text-align: center;
  box-shadow: 0 15px 50px #bd829020;
}

h1, h2 {
  font-family: 'Playfair Display', serif;
  color: #b36d7e;
  font-weight: 500;
}

h1 { font-size: 34px; }
h2 { font-size: 27px; }

p {
  font-size: 14px;
  line-height: 1.9;
}

.icon {
  font-size: 60px;
  margin-bottom: 17px;
}

button {
  border: none;
  background: #d88e9e;
  color: white;
  border-radius: 30px;
  padding: 14px 27px;
  margin-top: 22px;
  font-weight: 600;
  cursor: pointer;
  transition: .3s;
}

button:hover {
  background: #bb6f83;
  transform: translateY(-3px);
}

input {
  width: 100%;
  padding: 15px;
  border: 1px solid #ecc9ce;
  background: #fff9f8;
  border-radius: 13px;
  outline: none;
  text-align: center;
  letter-spacing: 5px;
  font-size: 16px;
  color: #80565e;
}

input:focus {
  border-color: #d88e9e;
}

.hidden {
  display: none !important;
}

/* SURAT */

.letter {
  background: #fffaf2;
  border: 1px solid #efdbcf;
  padding: 25px 21px;
  margin-top: 23px;
  border-radius: 5px;
  text-align: left;
  box-shadow: 3px 5px 15px #b38b7620;
  position: relative;
}

.letter:before {
  content: "♡";
  position: absolute;
  top: 9px;
  right: 14px;
  font-size: 22px;
  color: #d88e9e;
}

.letter p {
  margin-bottom: 13px;
  line-height: 2;
  color: #8d7070;
}

.letter .sign {
  text-align: right;
  font-family: 'Playfair Display', serif;
  font-style: italic;
  color: #b36d7e;
}

/* PASSWORD */

input {
  margin-top: 22px;
}

.error {
  color: #d16c83;
  margin-top: 12px;
  font-size: 12px;
  min-height: 17px;
}

/* TAMAN BUNGA */

#garden {
  min-height: 100vh;
  text-align: center;
  padding: 45px 15px;
  background: linear-gradient(#fff0ef,#fff9e9,#f6f5df);
  overflow: hidden;
  position: relative;
}

.garden-title {
  font-size: clamp(34px,7vw,49px);
  margin: 12px 0;
}

.garden-desc {
  color: #a77c83;
  margin-bottom: 15px;
}

.flowers {
  display: flex;
  justify-content: center;
  align-items: end;
  gap: clamp(0px,3vw,25px);
  min-height: 350px;
  max-width: 650px;
  margin: auto;
}

.flower {
  width: clamp(95px,25vw,165px);
  height: 300px;
  position: relative;
  transform-origin: bottom center;
  animation: sway 3s ease-in-out infinite;
}

.flower:nth-child(2) {
  height: 350px;
  animation-delay: .7s;
}

.flower:nth-child(3) {
  animation-delay: 1.3s;
}

@keyframes sway {
  0%,100% { transform: rotate(-4deg); }
  50% { transform: rotate(4deg); }
}

.head {
  position: absolute;
  width: 110px;
  height: 110px;
  left: 50%;
  top: 20px;
  transform: translateX(-50%);
}

.flower:nth-child(2) .head {
  top: 5px;
}

.petal {
  position: absolute;
  width: 27px;
  height: 48px;
  left: 41px;
  top: 2px;
  border-radius: 50%;
  transform-origin: 14px 53px;
  background: #ef8ca5;
  box-shadow: inset -3px -3px 5px #a94c6830;
}

.flower:nth-child(2) .petal {
  background: #f3b09f;
}

.flower:nth-child(3) .petal {
  background: #d982a7;
}

.center {
  position: absolute;
  width: 38px;
  height: 38px;
  left: 36px;
  top: 37px;
  border-radius: 50%;
  background: radial-gradient(circle,#bd7434,#713a20);
  border: 4px dotted #f1b75a;
  z-index: 2;
}

.stem {
  position: absolute;
  width: 7px;
  height: 195px;
  bottom: 0;
  left: 50%;
  transform: translateX(-50%);
  border-radius: 10px;
  background: linear-gradient(to right,#548b50,#8bb76d);
}

.flower:nth-child(2) .stem {
  height: 225px;
}

.leaf {
  position: absolute;
  width: 45px;
  height: 20px;
  background: #77a96c;
  border-radius: 100% 0 100% 0;
  bottom: 95px;
  left: calc(50% + 2px);
  transform: rotate(-25deg);
}

.leaf.right {
  left: auto;
  right: calc(50% + 2px);
  bottom: 145px;
  transform: scaleX(-1) rotate(-25deg);
}

.message {
  max-width: 510px;
  margin: 35px auto;
  padding: 28px 23px;
  border: 1px solid #f2d5d5;
  border-radius: 25px;
  background: #ffffffc9;
  box-shadow: 0 10px 30px #bd829020;
  line-height: 2;
}

.message h2 {
  margin-bottom: 15px;
}

.highlight {
  color: #d77f96;
  font-weight: 700;
  font-size: 16px;
}

/* ANIMASI TABURAN */

.particle {
  position: fixed;
  top: -35px;
  z-index: 20;
  pointer-events: none;
  animation: fall linear forwards;
}

@keyframes fall {
  to {
    transform: translateY(110vh) rotate(650deg);
    opacity: 0;
  }
}

.heart {
  position: fixed;
  bottom: -40px;
  z-index: 15;
  pointer-events: none;
  animation: rise linear forwards;
}

@keyframes rise {
  to {
    transform: translateY(-110vh) rotate(25deg) scale(1.3);
    opacity: 0;
  }
}

.footer {
  font-size: 12px;
  color: #bd999d;
  margin-top: 25px;
}

@media(max-width:420px) {
  .flowers { gap: 0; }
  .flower { height: 270px; }
  .flower:nth-child(2) { height: 310px; }
  .head { transform: translateX(-50%) scale(.82); }
}
</style>
</head>

<body>

{% if page == "home" %}

<!-- HALAMAN SURAT TERBUKA -->

<section class="screen">

<div class="card">

  <div class="icon">💌</div>

  <h1>Surat Terbuka</h1>

  <p style="margin-top:10px;color:#a17e81;">
    Untuk seseorang yang istimewa.
  </p>

  <div class="letter">

    <p><b>Untuk kamu, cantik. ♡</b></p>

    <p>
      Hai, bagaimana harimu?
      Semoga hari ini berjalan dengan baik dan
      banyak hal menyenangkan menghampirimu.
    </p>

    <p>
      Aku punya sedikit sesuatu untuk kamu.
      Mungkin sederhana, tetapi aku berharap
      bisa membuat harimu sedikit lebih indah.
    </p>

    <p>
      Aku ingin memberikan sesuatu yang bisa
      kamu simpan sebagai pengingat bahwa
      kamu adalah seseorang yang istimewa.
    </p>

    <p>
      Sebelum membuka hadiah kecil ini,
      ada satu kata yang harus kamu masukkan.
      Coba tebak, ya!
    </p>

    <p class="sign">
      Dengan penuh kasih, <br>
      Seseorang yang selalu ingin melihatmu bahagia ♡
    </p>

  </div>

  <button onclick="showPassword()">
    Baca dan Lanjutkan ♡
  </button>

  <!-- FORM PASSWORD -->

  <div id="passwordArea" class="hidden">

    <div class="icon" style="font-size:40px;margin-top:25px;">
      🔐
    </div>

    <h2>Hadiah Untukmu</h2>

    <p style="margin-top:10px;color:#a17e81;">
      Masukkan kata sandinya untuk membuka
      hadiah kecil dariku.
    </p>

    <form method="POST" action="/">
      <input
        type="password"
        name="password"
        placeholder="KATA SANDI"
        required
        autocomplete="off"
      >

      <button type="submit">
        Buka Hadiah ♡
      </button>
    </form>

    <p class="error">{{ error }}</p>

  </div>

  <p class="footer">
    Sebuah surat kecil, untuk seseorang yang besar artinya. 🌷
  </p>

</div>
</section>

{% elif page == "gift" %}

<!-- HALAMAN HADIAH -->

<section id="garden">

  <div style="font-size:35px;">🦋 🌸 🦋</div>

  <h1 class="garden-title">
    Taman Kecil Untukmu
  </h1>

  <p class="garden-desc">
    Ada hadiah kecil yang ingin aku berikan. ♡
  </p>

  <div class="flowers">

    <div class="flower">
      <div class="head"><div class="center"></div></div>
      <div class="stem"></div>
      <div class="leaf"></div>
      <div class="leaf right"></div>
    </div>

    <div class="flower">
      <div class="head"><div class="center"></div></div>
      <div class="stem"></div>
      <div class="leaf"></div>
      <div class="leaf right"></div>
    </div>

    <div class="flower">
      <div class="head"><div class="center"></div></div>
      <div class="stem"></div>
      <div class="leaf"></div>
      <div class="leaf right"></div>
    </div>

  </div>

  <p class="flower-label">
    Tiga bunga gerbera untuk satu orang istimewa.
  </p>

  <div class="message">

    <div style="font-size:32px;">💗</div>

    <h2>Untuk Kamu, Cantik!</h2>

    <p class="highlight">
      Ada 3 bunga gerbera untuk kamu ya!
    </p>

    <br>

    <p>
      Semangat menjalani hari-harimu ya, cantik.
      Jangan lupa bahagia dan tetap tersenyum,
      karena kamu pantas mendapatkan banyak
      hal baik dalam hidupmu.
    </p>

    <br>

    <p>
      Kalau suatu hari terasa melelahkan,
      ingat bahwa kamu tidak sendirian.
    </p>

    <br>

    <p class="highlight">
      Saya selalu ada di sini. ♡
    </p>

    <br>

    <p>
      Semoga tiga bunga kecil ini bisa menjadi
      pengingat bahwa ada seseorang yang selalu
      ingin melihatmu bahagia.
    </p>

    <div style="font-size:30px;margin-top:20px;">
      🌸 💗 🌸
    </div>

  </div>

  <div style="font-size:25px;">🌷 🦋 🌷</div>

  <p class="footer">
    Dibuat dengan penuh kasih untukmu ♡
  </p>

  <button onclick="window.location.href='/logout'">
    Kembali ke Awal
  </button>

</section>

<script>
// Membuat kelopak bunga
document.querySelectorAll(".head").forEach(head => {
  for(let i=0;i<12;i++){
    const petal = document.createElement("div");
    petal.className = "petal";
    petal.style.transform = `rotate(${i*30}deg)`;
    head.appendChild(petal);
  }
});

// Taburan bunga dan hati
function fallingParticles(){
  const symbols = ["💗","💕","🌸","🌷","✨","💖","🌺"];

  const item = document.createElement("div");
  item.className = "particle";
  item.innerHTML = symbols[Math.floor(Math.random()*symbols.length)];

  item.style.left = Math.random()*100+"vw";
  item.style.fontSize = (15+Math.random()*18)+"px";

  const duration = 4+Math.random()*5;
  item.style.animationDuration = duration+"s";

  document.body.appendChild(item);
  setTimeout(()=>item.remove(),duration*1000);
}

function floatingHearts(){
  const item = document.createElement("div");
  item.className = "heart";
  item.innerHTML = ["💗","💖","💕","💞"][
    Math.floor(Math.random()*4)
  ];

  item.style.left = Math.random()*100+"vw";

  const duration = 5+Math.random()*4;
  item.style.animationDuration = duration+"s";

  document.body.appendChild(item);
  setTimeout(()=>item.remove(),duration*1000);
}

// Efek kejutan ketika halaman hadiah dibuka
function celebration(){
  const symbols = ["💗","💖","🌸","✨","💕","🌷"];

  for(let i=0;i<70;i++){
    setTimeout(()=>{
      const item = document.createElement("div");
      item.className = "particle";
      item.innerHTML = symbols[Math.floor(Math.random()*symbols.length)];

      item.style.left = Math.random()*100+"vw";
      item.style.fontSize = (18+Math.random()*20)+"px";

      const duration = 3+Math.random()*3;
      item.style.animationDuration = duration+"s";

      document.body.appendChild(item);
      setTimeout(()=>item.remove(),duration*1000);
    },i*30);
  }
}

celebration();

setInterval(fallingParticles,450);
setInterval(floatingHearts,1100);
</script>

{% endif %}

<script>
function showPassword(){
  document.getElementById("passwordArea").classList.remove("hidden");
  document.getElementById("passwordArea").scrollIntoView({
    behavior:"smooth",
    block:"center"
  });
}
</script>

</body>
</html>
