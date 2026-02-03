# star-mine<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <title>Звёздная Шахта</title>

  <!-- Telegram Mini App -->
  <script src="https://telegram.org/js/telegram-web-app.js"></script>

  <style>
    body {
      margin: 0;
      background: #0b0b0b;
      color: #fff;
      font-family: Arial, sans-serif;
      text-align: center;
    }

    h1 {
      margin: 20px 0;
    }

    .game {
      display: grid;
      grid-template-columns: repeat(3, 90px);
      gap: 12px;
      justify-content: center;
      margin-top: 30px;
    }

    .block {
      background: #1f1f1f;
      border-radius: 14px;
      font-size: 32px;
      padding: 25px 0;
      cursor: pointer;
      transition: 0.2s;
    }

    .block:hover {
      background: #2c2c2c;
    }

    .spin {
      margin-top: 30px;
      background: linear-gradient(135deg, #ffcc00, #ff9900);
      border: none;
      border-radius: 16px;
      padding: 18px;
      font-size: 20px;
      width: 80%;
      cursor: pointer;
    }
  </style>
</head>
<body>

  <h1>🪨 ЗВЁЗДНАЯ ШАХТА</h1>

  <div class="game">
    <div class="block" onclick="mine()">⛏️</div
