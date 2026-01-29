# Birthday-
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Happy Birthday ❤️</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <!-- Google Font -->
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;500;700&display=swap" rel="stylesheet">

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Poppins', sans-serif;
    }

    body {
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      color: #fff;
      text-align: center;
      overflow-x: hidden;
    }

    section {
      min-height: 100vh;
      padding: 60px 20px;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
    }

    h1 {
      font-size: 3rem;
      margin-bottom: 10px;
    }

    h2 {
      font-size: 2rem;
      margin-bottom: 20px;
    }

    p {
      max-width: 700px;
      font-size: 1.1rem;
      line-height: 1.7;
    }

    .heart {
      font-size: 3rem;
      animation: pulse 1.5s infinite;
      margin: 20px 0;
    }

    @keyframes pulse {
      0% { transform: scale(1); }
      50% { transform: scale(1.2); }
      100% { transform: scale(1); }
    }

    .btn {
      margin-top: 30px;
      padding: 12px 30px;
      background: white;
      color: #ff6f91;
      border-radius: 30px;
      text-decoration: none;
      font-weight: 600;
      transition: 0.3s;
    }

    .btn:hover {
      transform: scale(1.05);
    }

    .footer {
      font-size: 0.9rem;
      opacity: 0.9;
      margin-top: 40px;
    }

    /* Floating hearts */
    .floating-heart {
      position: fixed;
      bottom: -10px;
      font-size: 20px;
      animation: floatUp 6s linear infinite;
      opacity: 0.8;
    }

    @keyframes floatUp {
      from {
        transform: translateY(0);
        opacity: 1;
      }
      to {
        transform: translateY(-110vh);
        opacity: 0;
      }
    }
  </style>
</head>

<body>

  <!-- Section 1 -->
  <section>
    <h1>Happy Birthday 💖</h1>
    <h2><!-- 💡 Her Name --> My Love</h2>
    <div class="heart">❤️</div>
    <p>
      Today isn’t just your birthday — it’s a reminder of how lucky I am to have you.
      You make my world brighter, calmer, and a thousand times better just by being in it.
    </p>
    <a href="#section2" class="btn">Click for a Surprise 🎁</a>
  </section>

  <!-- Section 2 -->
  <section id="section2">
    <h2>Why You’re So Special 🌸</h2>
    <p>
      You have the kindest heart, the prettiest smile, and a laugh that instantly fixes my bad days.
      Being with you feels like home.
      I promise to stand by you, cheer for you, and annoy you forever.
    </p>
    <div class="heart">💞</div>
    <a href="#section3" class="btn">One Last Thing 💌</a>
  </section>

  <!-- Section 3 -->
  <section id="section3">
    <h2>Forever Yours 🫶</h2>
    <p>
      No matter where life takes us, I hope I’m always someone who makes you feel loved,
      safe, and appreciated — because you deserve nothing less.
      Happy Birthday, beautiful. ❤️
    </p>
    <div class="heart">🎂</div>
    <div class="footer">
      Made with love by <!-- 💡 Your Name --> Sarthak
    </div>
  </section>

  <!-- Floating Hearts Script -->
  <script>
    function createHeart() {
      const heart = document.createElement('div');
      heart.className = 'floating-heart';
      heart.innerHTML = '❤️';
      heart.style.left = Math.random() * 100 + 'vw';
      heart.style.animationDuration = (Math.random() * 3 + 4) + 's';
      document.body.appendChild(heart);

      setTimeout(() => {
        heart.remove();
      }, 6000);
    }

    setInterval(createHeart, 400);
  </script>

</body>
</html>
