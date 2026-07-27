# html-14
<!DOCTYPE html>
<html lang="uz">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Mini-Loyiha 3: Navigatsiya Paneli</title>
  <style>
    /* ----------------------------------------------------
       1. UMUMIY VA REZET STILLAR
    ---------------------------------------------------- */
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background-color: #0f172a;
      color: #f8fafc;
      line-height: 1.6;
    }

    /* ----------------------------------------------------
       2. STICKY NAVBAR & GLASSMORPHISM
    ---------------------------------------------------- */
    nav {
      position: sticky;
      top: 0;
      z-index: 1000;
      background-color: rgba(15, 23, 42, 0.8);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      border-bottom: 1px solid rgba(255, 255, 255, 0.1);
      box-shadow: 0 4px 20px rgba(0, 0, 0, 0.3);
    }

    .nav-container {
      max-width: 1200px;
      margin: 0 auto;
      padding: 0 24px;
      height: 70px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    /* Logo stil va mikro-animatsiyasi */
    .logo {
      font-size: 1.5rem;
      font-weight: 700;
      color: #38bdf8;
      text-decoration: none;
      letter-spacing: 0.5px;
      transition: transform 0.3s ease;
    }

    .logo:hover {
      transform: scale(1.05);
    }

    /* ----------------------------------------------------
       3. MENYU HAVOLALARI VA INTERFAOL HOVER ANIMATSIYASI
    ---------------------------------------------------- */
    .nav-links {
      list-style: none;
      display: flex;
      gap: 12px;
    }

    .nav-links a {
      position: relative;
      color: #cbd5e1;
      text-decoration: none; /* text-decoration: none */
      padding: 8px 16px;
      border-radius: 8px;
      font-size: 0.95rem;
      font-weight: 500;
      transition: color 0.3s ease, transform 0.2s ease;
      display: inline-block;
    }

    /* Animatsiyali tag-chiziq (Underline indicator) yaratish */
    .nav-links a::after {
      content: '';
      position: absolute;
      bottom: 2px;
      left: 50%;
      width: 0;
      height: 2px;
      background-color: #38bdf8;
      border-radius: 2px;
      transition: width 0.3s ease, left 0.3s ease;
    }

    /* Hover effekti: Matn rangi, yuqoriga bir oz ko'tarilish va chiziq yoyilishi */
    .nav-links a:hover {
      color: #38bdf8;
      transform: translateY(-2px);
    }

    .nav-links a:hover::after {
      width: 60%;
      left: 20%;
    }

    /* Faol (Active) havola stili */
    .nav-links a.active {
      color: #0f172a;
      background-color: #38bdf8;
      font-weight: 600;
    }

    .nav-links a.active::after {
      display: none; /* Faol tugmada ostki chiziq shart emas */
    }

    /* Boshlash tugmasi va uning hover animatsiyasi */
    .nav-btn {
      background-color: #38bdf8;
      color: #0f172a;
      padding: 10px 22px;
      border-radius: 8px;
      font-weight: 600;
      text-decoration: none;
      font-size: 0.9rem;
      transition: all 0.3s ease;
      box-shadow: 0 4px 12px rgba(56, 189, 248, 0.2);
    }

    .nav-btn:hover {
      background-color: #0284c7;
      color: #ffffff;
      transform: translateY(-2px);
      box-shadow: 0 6px 18px rgba(56, 189, 248, 0.4);
    }

    /* ----------------------------------------------------
       4. RESPONSIVE DIZAYN (HAR XIL EKRANLAR UCHUN MOSLASHUVCHANLIK)
    ---------------------------------------------------- */
    /* Planshetlar va mobil qurilmalar uchun (768px va undan kichik) */
    @media (max-width: 768px) {
      .nav-container {
        height: auto;
        padding: 16px;
        flex-direction: column;
        gap: 16px;
      }

      .nav-links {
        width: 100%;
        justify-content: center;
        flex-wrap: wrap; /* Kichik ekranda sig'may qolsa keyingi qatorga o'tadi */
        gap: 8px;
      }

      .nav-links a {
        padding: 6px 12px;
        font-size: 0.88rem;
      }

      .nav-btn {
        width: 100%;
        text-align: center;
      }
    }

    /* Juda kichik ekranlar uchun (480px va undan kichik) */
    @media (max-width: 480px) {
      .logo {
        font-size: 1.3rem;
      }

      .nav-links {
        gap: 4px;
      }

      .nav-links a {
        padding: 6px 8px;
        font-size: 0.82rem;
      }
    }

    /* ----------------------------------------------------
       5. SAHIFA KONTENTI
    ---------------------------------------------------- */
    section {
      padding: 80px 24px;
      max-width: 900px;
      margin: 0 auto;
      min-height: 70vh;
    }

    section h1 {
      font-size: 2rem;
      color: #38bdf8;
      margin-bottom: 16px;
    }

    section p {
      color: #94a3b8;
      font-size: 1.05rem;
    }
  </style>
</head>
<body>

  <!-- Navigatsiya Paneli -->
  <nav>
    <div class="nav-container">
      <a href="#" class="logo">TechGennis</a>
      <ul class="nav-links">
        <li><a href="#bosh" class="active">Bosh sahifa</a></li>
        <li><a href="#kurslar">Kurslar</a></li>
        <li><a href="#haqida">Haqimizda</a></li>
        <li><a href="#aloqa">Aloqa</a></li>
      </ul>
      <a href="#" class="nav-btn">Boshlash</a>
    </div>
  </nav>

  <!-- Sahifa kontentlari (Scroll imkoniyatini ko'rish uchun) -->
  <section id="bosh">
    <h1>Bosh sahifa 👋</h1>
    <p>Sichqonchani menyular ustiga olib kelib ko'ring (yangi animatsiyalar qo'shildi) yoki brauzer oynasi o'lchamini kichiklashtirib responsive ko'rinishni tekshiring.</p>
  </section>

  <section id="kurslar">
    <h1>Kurslarimiz 📚</h1>
    <p>HTML, CSS va JavaScript bo'yicha eng so'nggi amaliy loyihalar.</p>
  </section>

</body>
</html>
