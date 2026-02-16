# escrow_webapp
/webapp
   index.html
   deal.html
   parties.html
   requisites.html
   style.css
   app.js
   <!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Гарант сервис</title>
  <link rel="stylesheet" href="style.css">
  <script src="https://telegram.org/js/telegram-web-app.js"></script>
</head>
<body>
  <div class="header">
    <h1>⚖️ Гарант сервис</h1>
    <p>Безопасные сделки под юридической защитой</p>
  </div>

  <div class="menu">
    <a href="deal.html" class="card">📄 Информация о сделке</a>
    <a href="parties.html" class="card">👥 Стороны сделки</a>
    <a href="requisites.html" class="card">💳 Реквизиты оплаты</a>
  </div>

  <script src="app.js"></script>
</body>
</html>
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Сделка</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <div class="header">
    <h1>📄 Данные сделки</h1>
  </div>

  <div class="content">
    <p><b>ID сделки:</b> <span id="dealId">—</span></p>
    <p><b>Статус:</b> Ожидает оплаты</p>
    <p><b>Сумма:</b> 0 USDT</p>
  </div>

  <a href="index.html" class="back">← Назад</a>

  <script src="app.js"></script>
</body>
</html>
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Стороны сделки</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <div class="header">
    <h1>👥 Участники</h1>
  </div>

  <div class="content">
    <p><b>Первая сторона ID:</b> <span id="firstParty">—</span></p>
    <p><b>Вторая сторона ID:</b> <span id="secondParty">—</span></p>
  </div>

  <a href="index.html" class="back">← Назад</a>

  <script src="app.js"></script>
</body>
</html>
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Реквизиты</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <div class="header">
    <h1>💳 Реквизиты гаранта</h1>
  </div>

  <div class="content">
    <p><b>USDT TRC20:</b></p>
    <div class="wallet">TXXXXXXX123456789</div>
    <p class="warn">Переводите строго указанную сумму с комментарием ID сделки.</p>
  </div>

  <a href="index.html" class="back">← Назад</a>
</body>
</html>
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #0e1621;
  color: white;
}

.header {
  text-align: center;
  padding: 20px;
  background: #16202a;
  border-bottom: 2px solid gold;
}

.menu {
  padding: 15px;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.card {
  background: #1f2a36;
  padding: 15px;
  text-decoration: none;
  color: white;
  border-radius: 10px;
  border: 1px solid gold;
  text-align: center;
  font-weight: bold;
}

.content {
  padding: 20px;
}

.wallet {
  background: black;
  padding: 10px;
  border-radius: 8px;
  margin-top: 10px;
  border: 1px solid gold;
  word-break: break-all;
}

.warn {
  margin-top: 10px;
  color: #ffcc00;
}

.back {
  display: block;
  margin: 20px;
  text-align: center;
  color: gold;
  text-decoration: none;
}
const tg = window.Telegram.WebApp;
tg.expand();

let data = {};
try {
  data = JSON.parse(tg.initDataUnsafe.start_param || "{}");
} catch(e) {}

if (document.getElementById("dealId"))
  document.getElementById("dealId").innerText = data.deal_id || "не указан";

if (document.getElementById("firstParty"))
  document.getElementById("firstParty").innerText = data.first_id || "не указан";

if (document.getElementById("secondParty"))
  document.getElementById("secondParty").innerText = data.second_id || "не указан";
  from aiogram.types import WebAppInfo, InlineKeyboardMarkup, InlineKeyboardButton

kb = InlineKeyboardMarkup(inline_keyboard=[
    [InlineKeyboardButton(
        text="Открыть гарант",
        web_app=WebAppInfo(url="https://your-site.com/webapp/index.html")
    )]
])

