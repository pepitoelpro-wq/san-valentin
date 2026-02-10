# sanvalentín.html  
  
<!DOCTYPE html>  
<html lang="es">  
<head>  
  <meta charset="UTF-8">  
  <title>💘 San Valentín 💘</title>  
  <style>  
    body {  
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);  
      font-family: 'Arial', sans-serif;  
      text-align: center;  
      padding-top: 80px;  
      color: #fff;  
    }  
  
    h1 {  
      font-size: 2.5em;  
    }  
  
    p {  
      font-size: 1.3em;  
      margin-bottom: 40px;  
    }  
  
    button {  
      font-size: 1.2em;  
      padding: 12px 25px;  
      border: none;  
      border-radius: 30px;  
      cursor: pointer;  
      margin: 10px;  
    }  
  
    #yes {  
      background-color: #ff4d6d;  
      color: white;  
    }  
  
    #no {  
      background-color: #6c757d;  
      color: white;  
      position: absolute;  
    }  
  </style>  
</head>  
<body>  
  
  <h1>💖 Hola, mi amor 💖</h1>  
  <p>  
    Entre todas las personas del mundo,<br>  
    te elegiría a vos una y mil veces.  
  </p>  
  
  <h2>¿Querés ser mi San Valentín? 🌹</h2>  
  
  <button id="yes" onclick="sayYes()">Sí 💕</button>  
  <button id="no" onmouseover="moveButton()">No 😅</button>  
  
  <script>  
    function sayYes() {  
      document.body.innerHTML = `  
        <h1>🥰💘 SÍIIII 💘🥰</h1>  
        <p>  
          Prometo besos, risas,<br>  
          y hacer de este San Valentín algo inolvidable.  
        </p>  
        <h2>Te amo ❤️</h2>  
      `;  
    }  
  
    function moveButton() {  
      const noBtn = document.getElementById("no");  
      const x = Math.random() * (window.innerWidth - 100);  
      const y = Math.random() * (window.innerHeight - 50);  
      noBtn.style.left = x + "px";  
      noBtn.style.top = y + "px";  
    }  
  </script>  
  
</body>  
</html>  
