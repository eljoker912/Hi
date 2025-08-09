<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>الجوكر</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Cairo:wght@400;700&display=swap');

  * {
    box-sizing: border-box;
  }
  body {
    margin: 0;
    font-family: 'Cairo', sans-serif;
    background-image: url('https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQi3u4Uj0yqC0xSx1sowupM4TgaVGSqVNaQlVjS3Dp04COWLlfFEFc8NpY&s=10');
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
    min-height: 100vh;
    color: #e50914;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    text-align: center;
    padding: 20px;
    position: relative;
  }
  body::before {
    content: "";
    position: fixed;
    top: 0; left: 0; right: 0; bottom: 0;
    background: rgba(0, 0, 0, 0.7);
    z-index: 0;
  }
  h1 {
    font-size: 3rem;
    margin: 20px 0 10px;
    text-shadow: 2px 2px 8px #000;
    letter-spacing: 0.1em;
    animation: glow 2s ease-in-out infinite alternate;
    position: relative;
    z-index: 1;
  }
  input[type="text"] {
    padding: 10px 15px;
    font-size: 1.1rem;
    border-radius: 25px;
    border: none;
    outline: none;
    width: 300px;
    max-width: 90vw;
    margin-top: 20px;
    box-shadow: 0 0 10px #e50914aa;
    position: relative;
    z-index: 1;
  }
  button {
    background-color: #e50914;
    border: none;
    padding: 12px 30px;
    margin-top: 15px;
    border-radius: 30px;
    color: #fff;
    font-size: 1.2rem;
    font-weight: 700;
    cursor: pointer;
    box-shadow: 0 5px 15px #f44336aa;
    transition: background-color 0.3s ease, box-shadow 0.3s ease;
    position: relative;
    z-index: 1;
  }
  button:hover {
    background-color: #b60d0d;
    box-shadow: 0 8px 20px #ff0000cc;
  }
  @keyframes glow {
    from {
      text-shadow:
        0 0 5px #e50914,
        0 0 10px #e50914,
        0 0 20px #f44336,
        0 0 30px #f44336,
        0 0 40px #f44336,
        0 0 50px #f44336;
    }
    to {
      text-shadow:
        0 0 10px #f44336,
        0 0 20px #f44336,
        0 0 30px #e50914,
        0 0 40px #e50914,
        0 0 50px #e50914,
        0 0 60px #e50914;
    }
  }
</style>
</head>
<body>

<h1>أهلا بيك في عالم الجوكر</h1>

<button id="openLinkBtn">افتح Hackertyper</button>

<!-- عنصر الصوت -->
<audio id="laughAudio" src="https://www.soundjay.com/human/laugh-evil-1.mp3" preload="auto"></audio>

<script>
  const button = document.getElementById('openLinkBtn');
  const audio = document.getElementById('laughAudio');

  // تشغيل الصوت عند تحميل الصفحة (مع محاولة تجنب حظر التشغيل التلقائي)
  window.addEventListener('load', () => {
    // بعض المتصفحات تمنع التشغيل التلقائي، بس نجرب
    audio.play().catch(() => {
      // ممكن تضيف تعليمات للمستخدم لتشغيل الصوت يدوياً لو حظر المتصفح
      console.log('Auto-play was prevented. User interaction required to play sound.');
    });
  });

  button.addEventListener('click', () => {
    window.open('https://hackertyper.net/', '_blank');
  });
</script>

</body>
</html>
