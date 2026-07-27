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
       2. STICKY NAVBAR (POSITION & BACKDROP-FILTER)
    ---------------------------------------------------- */
    nav {
      /* Sahifa scroll qilinganda tepada yopishib turishi uchun */
      position: sticky;
      top: 0;
      z-index: 1000;

      /* Glassmorphism (shaffof fon + xiralashtirish effekti) */
      background-color: rgba(15, 23, 42, 0.75);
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

      /* Flexbox orqali Logo, Menyular va Tugmani yonma-yon joylashtirish */
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    /* ----------------------------------------------------
       3. LOGO VA HAVOLALAR (FLEXBOX & HOVER)
    ---------------------------------------------------- */
    .logo {
      font-size: 1.5rem;
      font-weight: 700;
      color: #38bdf8;
      text-decoration: none; /* Havola ostidagi chiziqni olib tashlash */
      letter-spacing: 0.5px;
    }

    .nav-links {
      list-style: none; /* Ro'yxat nuqtalarini olib tashlash */
      display: flex;    /* Menyularni yonma-yon qilish */
      gap: 12px;
    }

    .nav-links a {
      color: #cbd5e1;
      text-decoration: none; /* text-decoration: none */
      padding: 8px 16px;
      border-radius: 8px;
      font-size: 0.95rem;
      font-weight: 500;
      transition: all 0.3s ease;
    }

    /* a:hover rangini va fonini o'zgartirish */
    .nav-links a:hover {
      color: #38bdf8;
      background-color: rgba(56, 189, 248, 0.1);
    }

    /* Faol menyu stili */
    .nav-links a.active {
      color: #0f172a;
      background-color: #38bdf8;
      font-weight: 600;
    }

    .nav-btn {
      background-color: #38bdf8;
      color: #0f172a;
      padding: 10px 20px;
      border-radius: 8px;
      font-weight: 600;
      text-decoration: none; /* text-decoration: none */
      font-size: 0.9rem;
      transition: background-color 0.3s ease;
    }

    .nav-btn:hover {
      background-color: #0284c7;
      color: #ffffff;
    }

    /* ----------------------------------------------------
       4. SAHIFA KONTENTI (SCROLL IMKONIYATI UCHUN)
    ---------------------------------------------------- */
    section {
      padding: 100px 24px;
      max-width: 900px;
      margin: 0 auto;
      min-height: 80vh; /* Sahifani uzun qilish uchun */
    }

    section h1 {
      font-size: 2.2rem;
      color: #38bdf8;
      margin-bottom: 16px;
    }

    section p {
      color: #94a3b8;
      font-size: 1.1rem;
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

  <!-- Sahifa kontentlari (Scroll qilib tekshirish uchun) -->
  <section id="bosh">
    <h1>Bosh sahifa 👋</h1>
    <p>Sahifani pastga scroll qilganingizda, navigatsiya paneli tepada yopishgan holda (sticky) ko'rinib turadi va orqasidagi kontent shaffof xiralashtirish (blur) effekti bilan ko'rinadi.</p>
  </section>

  <section id="kurslar">
    <h1>Kurslarimiz 📚</h1>
    <p>HTML, CSS, JavaScript va boshqa zamonaviy dasturlash kurslari bilan tanishing.</p>
  </section>

  <section id="haqida">
    <h1>Biz haqimizda ℹ️</h1>
    <p>Zamonaviy platformamiz orqali IT sohasini eng qulay va tushunarli usulda o'rganing.</p>
  </section>

</body>
</html>
