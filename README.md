<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <title>LENNON HUB</title>
  <style>
    body {
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      background: #111;
      font-family: Arial, sans-serif;
      color: white;
    }
    .container {
      text-align: center;
    }
    button {
      background-color: #28a745; /* verde */
      border: none;
      padding: 15px 30px;
      font-size: 18px;
      font-weight: bold;
      color: white;
      border-radius: 12px;
      cursor: pointer;
      transition: transform 0.2s;
    }
    button:hover {
      transform: scale(1.05);
    }
    .mensagem {
      margin-top: 20px;
      font-size: 22px;
      font-weight: bold;
      color: #ff4747; /* vermelho chamativo */
      display: none;
    }
  </style>
</head>
<body>
  <div class="container">
    <button onclick="mostrarMensagem()">LENNON HUB</button>
    <div class="mensagem" id="msg">TOMOU SCAM, VALEU PELA CHICLETERA</div>
  </div>

  <script>
    function mostrarMensagem() {
      document.getElementById("msg").style.display = "block";
    }
  </script>
</body>
</html>
