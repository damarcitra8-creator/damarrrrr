
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Damar — My Dream SMPN 1 Wangon</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800&family=Playfair+Display:wght@600;700&display=swap');

:root {
  --blue: #1677d2;
  --dark: #102d50;
  --light: #eaf5ff;
  --white: #ffffff;
  --glass: rgba(255,255,255,.68);
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  scroll-behavior: smooth;
}

body {
  font-family: 'Poppins', sans-serif;
  background: linear-gradient(135deg,#e7f4ff,#f8fbff,#dceeff);
  color: var(--dark);
  overflow-x: hidden;
}

body::before {
  content: "";
  position: fixed;
  width: 350px;
  height: 350px;
  border-radius: 50%;
  background: rgba(55,155,255,.15);
  filter: blur(90px);
  top: 10%;
  left: -150px;
  z-index: -1;
}

body::after {
  content: "";
  position: fixed;
  width: 350px;
  height: 350px;
  border-radius: 50%;
  background: rgba(105,190,255,.18);
  filter: blur(100px);
  bottom: 0;
  right: -150px;
  z-index: -1;
}

a {
  text-decoration: none;
  color: inherit;
}

button {
  font-family: inherit;
  cursor: pointer;
  border: none;
}

.navbar {
  position: fixed;
  top: 14px;
  left: 4%;
  width: 92%;
  z-index: 100;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px 22px;
  border: 1px solid rgba(255,255,255,.8);
  border-radius: 22px;
  background: rgba(255,255,255,.75);
  backdrop-filter: blur(18px);
  box-shadow: 0 8px 30px rgba(30,100,170,.1);
}

.brand {
  display: flex;
  align-items: center;
  gap: 12px;
  font-size: 19px;
  font-weight: 800;
  color: #124b83;
}

.brand-logo {
  width: 43px;
  height: 43px;
  border-radius: 13px;
  background: linear-gradient(135deg,#0d64b8,#68baff);
  display: grid;
  place-items: center;
  color: white;
  font-size: 13px;
  font-weight: 800;
}

.nav-links {
  display: flex;
  gap: 23px;
  align-items: center;
  font-size: 13px;
  font-weight: 600;
}

.nav-links a {
  transition: .3s;
}

.nav-links a:hover {
  color: #1688ed;
}

.menu-btn {
  display: none;
  font-size: 26px;
  color: var(--dark);
  background: transparent;
}

.hero {
  min-height: 100vh;
  padding: 150px 8% 80px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 40px;
}

.hero-content {
  max-width: 650px;
  animation: slideUp 1s ease both;
}

.eyebrow {
  color: #2586d8;
  letter-spacing: 4px;
  font-size: 12px;
  font-weight: 800;
  margin-bottom: 20px;
}

.hero h1 {
  font-family: 'Playfair Display',serif;
  font-size: clamp(43px,7vw,80px);
  line-height: 1.12;
  margin-bottom: 23px;
  color: #102f54;
}

.hero h1 span {
  color: #278be0;
}

.hero p {
  color: #617a95;
  line-height: 1.9;
  font-size: 14px;
  max-width: 520px;
}

.hero-buttons {
  display: flex;
  gap: 12px;
  flex-wrap: wrap;
  margin-top: 30px;
}

.btn {
  display: inline-block;
  padding: 13px 23px;
  border-radius: 13px;
  background: linear-gradient(135deg,#176cc0,#50aaff);
  color: white;
  font-size: 13px;
  font-weight: 700;
  box-shadow: 0 8px 22px rgba(30,125,210,.2);
  transition: .3s;
}

.btn:hover {
  transform: translateY(-4px);
  box-shadow: 0 12px 28px rgba(30,125,210,.3);
}

.btn-outline {
  background: rgba(255,255,255,.7);
  color: #176cc0;
  border: 1px solid #b9dfff;
  box-shadow: none;
}

.hero-card {
  width: min(330px,100%);
  padding: 35px 25px;
  text-align: center;
  background: var(--glass);
  border: 1px solid white;
  border-radius: 30px;
  backdrop-filter: blur(18px);
  box-shadow: 0 20px 55px rgba(40,110,180,.13);
  animation: float 5s ease-in-out infinite;
}

.school-logo {
  width: 125px;
  height: 125px;
  margin: 0 auto 20px;
  border-radius: 50%;
  border: 5px solid white;
  background: linear-gradient(145deg,#e3f3ff,#8ccaff);
  display: grid;
  place-items: center;
  color: #145a9c;
  font-size: 20px;
  font-weight: 800;
  box-shadow: 0 10px 30px rgba(30,100,170,.15);
}

.hero-card h3 {
  font-size: 19px;
  margin-bottom: 8px;
}

.hero-card p {
  font-size: 12px;
  line-height: 1.8;
  color: #7189a0;
}

section {
  padding: 90px 8%;
}

.section-heading {
  text-align: center;
  margin-bottom: 45px;
}

.section-heading small {
  color: #2386d8;
  font-size: 11px;
  letter-spacing: 4px;
  font-weight: 800;
}

.section-heading h2 {
  font-family: 'Playfair Display',serif;
  font-size: clamp(30px,5vw,46px);
  margin-top: 10px;
}

.section-heading p {
  color: #71879d;
  font-size: 13px;
  margin-top: 12px;
}

.glass {
  background: var(--glass);
  border: 1px solid rgba(255,255,255,.9);
  border-radius: 25px;
  backdrop-filter: blur(16px);
  box-shadow: 0 12px 35px rgba(30,100,170,.08);
}

.about-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 25px;
}

.about-card {
  padding: 30px;
}

.about-card h3 {
  font-size: 21px;
  margin-bottom: 15px;
}

.about-card p {
  font-size: 13px;
  color: #667f98;
  line-height: 2;
}

.info-list {
  display: grid;
  gap: 13px;
  margin-top: 20px;
}

.info-item {
  display: flex;
  justify-content: space-between;
  gap: 10px;
  padding-bottom: 12px;
  border-bottom: 1px solid rgba(50,120,180,.12);
  font-size: 12px;
}

.info-item span:first-child {
  color: #7890a8;
}

.info-item span:last-child {
  font-weight: 700;
  text-align: right;
}

.goal-grid {
  display: grid;
  grid-template-columns: repeat(3,1fr);
  gap: 20px;
}

.goal-card {
  padding: 26px;
  transition: .35s;
}

.goal-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 20px 45px rgba(30,110,190,.14);
}

.goal-number {
  width: 43px;
  height: 43px;
  border-radius: 14px;
  display: grid;
  place-items: center;
  background: linear-gradient(135deg,#d9edff,#9fd1ff);
  color: #1768b5;
  font-weight: 800;
  margin-bottom: 18px;
}

.goal-card h3 {
  font-size: 16px;
  margin-bottom: 10px;
}

.goal-card p {
  color: #71879d;
  font-size: 12px;
  line-height: 1.9;
}

.timeline {
  max-width: 700px;
  margin: auto;
  position: relative;
}

.timeline::before {
  content: "";
  position: absolute;
  top: 0;
  bottom: 0;
  left: 17px;
  width: 2px;
  background: #a8d6ff;
}

.timeline-item {
  position: relative;
  padding: 0 0 30px 55px;
}

.timeline-dot {
  position: absolute;
  left: 8px;
  top: 4px;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #2386d8;
  border: 4px solid #dcefff;
}

.timeline-item h3 {
  font-size: 16px;
  margin-bottom: 8px;
}

.timeline-item p {
  font-size: 12px;
  color: #71879d;
  line-height: 1.8;
}

.school-section {
  text-align: center;
}

.school-panel {
  max-width: 800px;
  margin: auto;
  padding: 40px 30px;
}

.school-panel h3 {
  font-size: 25px;
  margin-bottom: 12px;
}

.school-panel p {
  max-width: 600px;
  margin: auto;
  color: #71879d;
  font-size: 13px;
  line-height: 2;
}

.music-card {
  max-width: 650px;
  margin: auto;
  padding: 35px;
  text-align: center;
}

.music-card .eyebrow {
  margin-bottom: 12px;
}

.music-card h2 {
  font-family: 'Playfair Display',serif;
  font-size: 35px;
  margin-bottom: 12px;
}

.music-card p {
  color: #758ba1;
  font-size: 12px;
  line-height: 1.8;
}

.music-controls {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 25px;
  margin: 27px 0;
}

.music-btn {
  width: 55px;
  height: 55px;
  border-radius: 50%;
  background: linear-gradient(135deg,#176cc0,#51aaff);
  color: white;
  font-size: 19px;
  box-shadow: 0 8px 20px rgba(30,120,210,.2);
  transition: .25s;
}

.music-btn:hover {
  transform: scale(1.08);
}

.music-btn.secondary {
  width: 40px;
  height: 40px;
  background: #e0f1ff;
  color: #176cc0;
  box-shadow: none;
  font-size: 15px;
}

.progress-area {
  margin-top: 20px;
}

#progress {
  width: 100%;
  accent-color: #2187d9;
  cursor: pointer;
}

.time-row {
  display: flex;
  justify-content: space-between;
  font-size: 11px;
  color: #8297aa;
  margin-top: 5px;
}

.music-status {
  margin-top: 15px;
  font-size: 11px;
  color: #2181ce;
  min-height: 20px;
}

.comment-wrap {
  max-width: 750px;
  margin: auto;
}

.comment-form {
  padding: 28px;
  margin-bottom: 25px;
}

.field {
  width: 100%;
  padding: 14px 16px;
  border: 1px solid #d3e8fa;
  border-radius: 13px;
  background: rgba(255,255,255,.8);
  outline: none;
  font-family: inherit;
  font-size: 13px;
  color: #173b60;
  margin-bottom: 13px;
}

.field:focus {
  border-color: #55a9ef;
  box-shadow: 0 0 0 3px rgba(60,150,230,.1);
}

textarea.field {
  resize: vertical;
  min-height: 100px;
}

.comment-list {
  display: grid;
  gap: 13px;
}

.comment {
  padding: 20px;
  animation: slideUp .5s ease both;
}

.comment strong {
  font-size: 13px;
}

.comment p {
  font-size: 12px;
  line-height: 1.8;
  color: #71879d;
  margin-top: 8px;
  overflow-wrap: anywhere;
}

.support-card {
  max-width: 750px;
  margin: 35px auto 0;
  padding: 30px;
  text-align: center;
}

.support-card h3 {
  font-size: 20px;
  margin-bottom: 10px;
}

.support-card p {
  color: #71879d;
  font-size: 12px;
}

.support-count {
  font-size: 35px;
  font-weight: 800;
  color: #2186d8;
  margin: 12px 0;
}

.support-btn {
  padding: 12px 25px;
  border-radius: 12px;
  color: white;
  background: linear-gradient(135deg,#176cc0,#51aaff);
  font-weight: 700;
}

footer {
  text-align: center;
  padding: 35px 20px;
  background: rgba(255,255,255,.45);
  border-top: 1px solid white;
}

footer h3 {
  font-size: 18px;
  margin-bottom: 8px;
}

footer p {
  color: #7890a8;
  font-size: 11px;
  line-height: 1.8;
}

.reveal {
  opacity: 0;
  transform: translateY(35px);
  transition: opacity .8s ease, transform .8s ease;
}

.reveal.show {
  opacity: 1;
  transform: translateY(0);
}

.popup {
  position: fixed;
  inset: 0;
  z-index: 300;
  background: rgba(10,35,60,.55);
  backdrop-filter: blur(8px);
  display: grid;
  place-items: center;
  padding: 20px;
  opacity: 0;
  visibility: hidden;
  transition: .4s;
}

.popup.active {
  opacity: 1;
  visibility: visible;
}

.popup-content {
  width: min(420px,100%);
  padding: 35px;
  text-align: center;
  border-radius: 25px;
  background: white;
  transform: translateY(25px) scale(.95);
  transition: .4s;
}

.popup.active .popup-content {
  transform: translateY(0) scale(1);
}

.popup-content h2 {
  font-family: 'Playfair Display',serif;
  margin-bottom: 12px;
}

.popup-content p {
  color: #71879d;
  font-size: 12px;
  line-height: 1.9;
  margin-bottom: 22px;
}

@keyframes slideUp {
  from { opacity: 0; transform: translateY(30px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes float {
  0%,100% { transform: translateY(0); }
  50% { transform: translateY(-12px); }
}

@media(max-width:800px) {
  .nav-links {
    display: none;
    position: absolute;
    top: 75px;
    left: 0;
    width: 100%;
    padding: 20px;
    background: rgba(255,255,255,.96);
    border-radius: 18px;
    flex-direction: column;
    gap: 18px;
    box-shadow: 0 12px 25px rgba(30,100,170,.12);
  }

  .nav-links.active {
    display: flex;
  }

  .menu-btn {
    display: block;
  }

  .hero {
    flex-direction: column;
    text-align: center;
    padding-top: 145px;
  }

  .hero p {
    margin: auto;
  }

  .hero-buttons {
    justify-content: center;
  }

  .hero-card {
    margin-top: 15px;
  }

  .about-grid {
    grid-template-columns: 1fr;
  }

  .goal-grid {
    grid-template-columns: 1fr 1fr;
  }
}

@media(max-width:500px) {
  .navbar {
    padding: 12px 15px;
  }

  .brand {
    font-size: 15px;
  }

  .brand-logo {
    width: 38px;
    height: 38px;
  }

  section {
    padding: 70px 6%;
  }

  .goal-grid {
    grid-template-columns: 1fr;
  }

  .about-card, .music-card {
    padding: 23px;
  }

  .music-card h2 {
    font-size: 29px;
  }

  .hero {
    padding-left: 6%;
    padding-right: 6%;
  }
}
</style>
</head>

<body>

<nav class="navbar">
  <a href="#home" class="brand">
    <div class="brand-logo">DW</div>
    DAMAR / MY DREAM
  </a>

  <div class="nav-links" id="navLinks">
    <a href="#home">Beranda</a>
    <a href="#about">Tentang</a>
    <a href="#dreams">Harapan</a>
    <a href="#plan">Rencana</a>
    <a href="#music">Musik</a>
    <a href="#comments">Pesan</a>
  </div>

  <button class="menu-btn" onclick="toggleMenu()">☰</button>
</nav>

<header class="hero" id="home">
  <div class="hero-content">
    <div class="eyebrow">MY FUTURE • MY JOURNEY</div>

    <h1>My Dream,<br>
      <span>SMPN 1 Wangon.</span>
    </h1>

    <p>
      Setiap orang punya tujuan dan harapan masing-masing.
      Salah satu harapanku adalah bisa melanjutkan sekolah
      di SMP Negeri 1 Wangon dan menjadi pribadi yang lebih baik.
    </p>

    <div class="hero-buttons">
      <a href="#dreams" class="btn">Lihat Harapanku</a>
      <button class="btn btn-outline" onclick="openPopup()">Pesan Damar</button>
    </div>
  </div>

  <div class="hero-card">
    <div class="school-logo">SMPN<br>1 W</div>
    <h3>SMP Negeri 1 Wangon</h3>
    <p>Sebuah tempat yang ingin menjadi bagian dari perjalanan masa depanku.</p>
  </div>
</header>

<section id="about">
  <div class="section-heading reveal">
    <small>ABOUT ME</small>
    <h2>Tentang Damar</h2>
    <p>Sedikit cerita tentang diriku dan harapan yang ingin aku capai.</p>
  </div>

  <div class="about-grid">
    <div class="glass about-card reveal">
      <h3>Halo, aku Damar.</h3>
      <p>
        Aku ingin terus belajar, mencoba hal baru, dan mengembangkan
        kemampuan yang aku punya. Aku tahu perjalanan ke depannya
        tidak selalu mudah, tetapi aku ingin berusaha semaksimal mungkin.
      </p>
    </div>

    <div class="glass about-card reveal">
      <h3>Profil Singkat</h3>
      <div class="info-list">
        <div class="info-item">
          <span>Nama</span>
          <span>Damar</span>
        </div>
        <div class="info-item">
          <span>Tujuan sekolah</span>
          <span>SMPN 1 Wangon</span>
        </div>
        <div class="info-item">
          <span>Minat</span>
          <span>Teknologi dan coding</span>
        </div>
        <div class="info-item">
          <span>Harapan</span>
          <span>Menjadi lebih baik</span>
        </div>
      </div>
    </div>
  </div>
</section>

<section id="dreams">
  <div class="section-heading reveal">
    <small>MY EXPECTATIONS</small>
    <h2>Harapan dan Cita-citaku</h2>
    <p>Hal-hal yang ingin aku lakukan jika nanti menjadi siswa SMPN 1 Wangon.</p>
  </div>

  <div class="goal-grid">
    <div class="glass goal-card reveal">
      <div class="goal-number">01</div>
      <h3>Menjadi Siswa yang Baik</h3>
      <p>
        Aku ingin menjadi siswa yang disiplin, bertanggung jawab,
        menghormati guru, dan menghargai teman.
      </p>
    </div>

    <div class="glass goal-card reveal">
      <div class="goal-number">02</div>
      <h3>Aktif Berorganisasi</h3>
      <p>
        Aku ingin ikut kegiatan sekolah, belajar bekerja sama,
        dan berani menyampaikan pendapat.
      </p>
    </div>

    <div class="glass goal-card reveal">
      <div class="goal-number">03</div>
      <h3>Bergabung dengan OSIS</h3>
      <p>
        Aku berharap bisa bergabung dengan OSIS dan ikut
        berkontribusi dalam kegiatan sekolah.
      </p>
    </div>

    <div class="glass goal-card reveal">
      <div class="goal-number">04</div>
      <h3>Rajin Belajar</h3>
      <p>
        Aku ingin meningkatkan kemampuan belajar dan mendapatkan
        hasil yang membanggakan.
      </p>
    </div>

    <div class="glass goal-card reveal">
      <div class="goal-number">05</div>
      <h3>Mengembangkan Bakat</h3>
      <p>
        Aku ingin terus mengembangkan kreativitas, terutama
        dalam bidang teknologi dan coding.
      </p>
    </div>

    <div class="glass goal-card reveal">
      <div class="goal-number">06</div>
      <h3>Bermanfaat bagi Orang Lain</h3>
      <p>
        Aku ingin menjadi teman yang baik, saling membantu,
        dan membawa hal positif di lingkungan sekolah.
      </p>
    </div>
  </div>
</section>

<section id="plan">
  <div class="section-heading reveal">
    <small>MY JOURNEY</small>
    <h2>Langkah Menuju Impian</h2>
    <p>Semua harapan perlu usaha dan proses.</p>
  </div>

  <div class="timeline">
    <div class="timeline-item reveal">
      <div class="timeline-dot"></div>
      <h3>Terus Mempersiapkan Diri</h3>
      <p>Belajar dengan sungguh-sungguh dan mempersiapkan diri untuk jenjang SMP.</p>
    </div>

    <div class="timeline-item reveal">
      <div class="timeline-dot"></div>
      <h3>Menjadi Siswa SMPN 1 Wangon</h3>
      <p>Berusaha agar bisa menjadi bagian dari keluarga besar SMP Negeri 1 Wangon.</p>
    </div>

    <div class="timeline-item reveal">
      <div class="timeline-dot"></div>
      <h3>Aktif dalam Kegiatan Sekolah</h3>
      <p>Mencoba pengalaman baru, mengikuti kegiatan, dan belajar berorganisasi.</p>
    </div>

    <div class="timeline-item reveal">
      <div class="timeline-dot"></div>
      <h3>Menjadi Lebih Baik</h3>
      <p>Terus berkembang, belajar dari kesalahan, dan tidak mudah menyerah.</p>
    </div>
  </div>
</section>

<section class="school-section" id="school">
  <div class="section-heading reveal">
    <small>MY DREAM SCHOOL</small>
    <h2>SMP Negeri 1 Wangon</h2>
  </div>

  <div class="glass school-panel reveal">
    <div class="school-logo">SMPN<br>1 W</div>
    <h3>SMP Negeri 1 Wangon</h3>
    <p>
      Sekolah yang ingin aku tuju untuk melanjutkan pendidikan.
      Aku berharap bisa belajar banyak hal, mendapatkan pengalaman baru,
      bertemu teman-teman baru, dan ikut memberikan hal positif
      bagi lingkungan sekolah.
    </p>
    <br>
    <a class="btn" href="https://www.google.com/search?q=SMP+Negeri+1+Wangon"
       target="_blank" rel="noopener">Kenali Sekolah</a>
  </div>
</section>

<section id="music">
  <div class="section-heading reveal">
    <small>A SOUNDTRACK FOR THE JOURNEY</small>
    <h2>Musik Pilihanku</h2>
    <p>Sebuah lagu untuk menemani perjalanan menuju impian.</p>
  </div>

  <div class="glass music-card reveal">
    <div class="eyebrow">DAMAR'S PLAYLIST</div>
    <h2>My Journey</h2>
    <p>Simpan lagu pilihanmu dengan nama <b>music.mp3</b> di folder yang sama dengan index.html.</p>

    <audio id="audio" preload="metadata">
      <source src="./music.mp3" type="audio/mpeg">
    </audio>

    <div class="music-controls">
      <button class="music-btn secondary" onclick="restartMusic()" aria-label="Ulangi">↺</button>
      <button class="music-btn" id="playBtn" onclick="toggleMusic()" aria-label="Putar">▶</button>
      <button class="music-btn secondary" onclick="nextMusic()" aria-label="Mulai ulang">↻</button>
    </div>

    <div class="progress-area">
      <input type="range" id="progress" min="0" max="100" value="0">
      <div class="time-row">
        <span id="currentTime">00:00</span>
        <span id="duration">00:00</span>
      </div>
    </div>

    <div class="music-status" id="musicStatus">
      Tekan Play untuk memutar musik.
    </div>
  </div>
</section>

<section id="comments">
  <div class="section-heading reveal">
    <small>YOUR WORDS MATTER</small>
    <h2>Pesan dan Dukungan</h2>
    <p>Tinggalkan pesan atau dukungan untuk perjalanan Damar.</p>
  </div>

  <div class="comment-wrap">
    <div class="glass comment-form reveal">
      <input class="field" id="commentName" type="text"
        maxlength="35" placeholder="Nama kamu">

      <textarea class="field" id="commentText"
        maxlength="300" placeholder="Tulis pesan atau dukungan..."></textarea>

      <button class="btn" onclick="addComment()">Kirim Pesan</button>
    </div>

    <div class="comment-list" id="commentList"></div>

    <div class="glass support-card reveal">
      <h3>Dukung Perjalanan Damar</h3>
      <p>Berikan dukungan sederhana untuk harapan ini.</p>
      <div class="support-count" id="supportCount">0</div>
      <button class="support-btn" onclick="giveSupport()">Berikan Dukungan</button>
    </div>
  </div>
</section>

<footer>
  <h3>Made with purpose by Damar.</h3>
  <p>
    Ini adalah bagian kecil dari harapan dan perjalanan yang ingin aku capai.<br>
    Terima kasih sudah melihat website ini. Maaf jika ada kesalahan.
  </p>
  <p style="margin-top:15px;">© 2026 Damar — My Dream</p>
</footer>

<div class="popup" id="popup">
  <div class="popup-content">
    <h2>Sedikit Pesan dariku</h2>
    <p>
      Aku tahu untuk mencapai sesuatu butuh proses.
      Aku cuma ingin terus berusaha dan tidak menyia-nyiakan kesempatan
      yang ada. Semoga suatu hari nanti harapan ini bisa terwujud.
    </p>
    <button class="btn" onclick="closePopup()">Mengerti</button>
  </div>
</div>

<script>
// MENU NAVIGASI
function toggleMenu() {
  document.getElementById("navLinks").classList.toggle("active");
}

document.querySelectorAll(".nav-links a").forEach(link => {
  link.addEventListener("click", () => {
    document.getElementById("navLinks").classList.remove("active");
  });
});

// ANIMASI SCROLL
const observer = new IntersectionObserver(entries => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add("show");
    }
  });
}, { threshold: 0.12 });

document.querySelectorAll(".reveal").forEach(el => {
  observer.observe(el);
});

// POPUP
function openPopup() {
  document.getElementById("popup").classList.add("active");
}

function closePopup() {
  document.getElementById("popup").classList.remove("active");
}

// PEMUTAR MUSIK
const audio = document.getElementById("audio");
const playBtn = document.getElementById("playBtn");
const progress = document.getElementById("progress");
const currentTime = document.getElementById("currentTime");
const duration = document.getElementById("duration");
const musicStatus = document.getElementById("musicStatus");

function formatTime(seconds) {
  if (!Number.isFinite(seconds)) return "00:00";
  const mins = Math.floor(seconds / 60);
  const secs = Math.floor(seconds % 60);
  return String(mins).padStart(2,"0") + ":" +
         String(secs).padStart(2,"0");
}

async function toggleMusic() {
  if (audio.paused) {
    try {
      await audio.play();
      playBtn.textContent = "Ⅱ";
      musicStatus.textContent = "Musik sedang diputar.";
    } catch (error) {
      playBtn.textContent = "▶";
      musicStatus.textContent =
        "Musik belum ditemukan. Pastikan music.mp3 ada di folder index.html.";
      console.error("Audio error:", error);
    }
  } else {
    audio.pause();
    playBtn.textContent = "▶";
    musicStatus.textContent = "Musik dijeda.";
  }
}

function restartMusic() {
  audio.currentTime = 0;
  audio.play().then(() => {
    playBtn.textContent = "Ⅱ";
    musicStatus.textContent = "Musik diputar dari awal.";
  }).catch(() => {
    musicStatus.textContent = "File musik belum bisa dibuka.";
  });
}

function nextMusic() {
  restartMusic();
}

audio.addEventListener("loadedmetadata", () => {
  duration.textContent = formatTime(audio.duration);
  musicStatus.textContent = "Musik siap diputar.";
});

audio.addEventListener("timeupdate", () => {
  currentTime.textContent = formatTime(audio.currentTime);

  if (Number.isFinite(audio.duration) && audio.duration > 0) {
    progress.value = (audio.currentTime / audio.duration) * 100;
  }
});

progress.addEventListener("input", () => {
  if (Number.isFinite(audio.duration) && audio.duration > 0) {
    audio.currentTime = (progress.value / 100) * audio.duration;
  }
});

audio.addEventListener("ended", () => {
  playBtn.textContent = "▶";
});

audio.addEventListener("error", () => {
  playBtn.textContent = "▶";
  musicStatus.textContent =
    "File tidak terbaca. Periksa lokasi dan nama music.mp3.";
});

// KOMENTAR
function getComments() {
  try {
    return JSON.parse(localStorage.getItem("damarComments")) || [];
  } catch {
    return [];
  }
}

function renderComments() {
  const list = document.getElementById("commentList");
  const comments = getComments();

  list.innerHTML = "";

  comments.slice().reverse().forEach(item => {
    const card = document.createElement("div");
    card.className = "glass comment";

    const name = document.createElement("strong");
    name.textContent = "Dari: " + item.name;

    const message = document.createElement("p");
    message.textContent = item.message;

    card.appendChild(name);
    card.appendChild(message);
    list.appendChild(card);
  });
}

function addComment() {
  const nameInput = document.getElementById("commentName");
  const messageInput = document.getElementById("commentText");

  const name = nameInput.value.trim();
  const message = messageInput.value.trim();

  if (!name || !message) {
    alert("Isi nama dan pesan terlebih dahulu.");
    return;
  }

  const comments = getComments();
  comments.push({ name, message });

  try {
    localStorage.setItem("damarComments", JSON.stringify(comments));
    nameInput.value = "";
    messageInput.value = "";
    renderComments();
  } catch {
    alert("Pesan tidak bisa disimpan di browser ini.");
  }
}

renderComments();

// DUKUNGAN
function getSupport() {
  return Number(localStorage.getItem("damarSupport")) || 0;
}

function updateSupport() {
  document.getElementById("supportCount").textContent = getSupport();
}

function giveSupport() {
  const count = getSupport() + 1;

  try {
    localStorage.setItem("damarSupport", count);
    updateSupport();
  } catch {
    alert("Dukungan tidak bisa disimpan di browser ini.");
  }
}

updateSupport();
</script>

</body>
</html>
