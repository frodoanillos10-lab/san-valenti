<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>¿Quieres ser mi Valentín?</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: linear-gradient(135deg, #ffb6c1, #ffe4e1);
      height: 100vh;
      margin: 0;
      display: flex;
      align-items: center;
      justify-content: center;
      text-align: center;
    }
    .box {
      background: white;
      padding: 30px;
      border-radius: 20px;
      box-shadow: 0 10px 25px rgba(0,0,0,0.2);
    }
    button {
      padding: 15px 25px;
      font-size: 18px;
      border: none;
      border-radius: 25px;
      cursor: pointer;
      margin: 10px;
      transition: all 0.3s ease;
    }
    #yes {
      background: #ff4d6d;
      color: white;
    }
    #no {
      background: #6c757d;
      color: white;
    }
  </style>
</head>
<body>

<div class="box" id="question">
  <h1>¿Quieres ser mi Valentín? 💘</h1>
  <button id="yes">Sí 💖</button>
  <button id="no">No 🙈</button>
</div>

<script>
  const yes = document.getElementById("yes");
  const no = document.getElementById("no");

  let scale = 1;

  no.addEventListener("click", () => {
    scale += 0.2;
    yes.style.transform = `scale(${scale})`;
  });

  yes.addEventListener("click", () => {
    document.body.innerHTML = `
      <div class="box">
        <h1>💘 San Valentín 💘</h1>
        <p><strong>📅 14 de febrero</strong></p>
        <p><strong>⏰ 21:00 horas</strong></p>
        <p>👗 Vestirse elegante</p>
        <p><strong>Te amo ❤️</strong></p>
      </div>
    `;
  });
</script>

</body>
</html>

