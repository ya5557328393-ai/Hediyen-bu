# Hediyen-bu
<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Doğum Günü Kutlaması</title>
  <style>
    body {
      margin: 0;
      font-family: 'Segoe UI', sans-serif;
      background: linear-gradient(to bottom right, #fce4ec, #e0f7fa);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      min-height: 100vh;
      text-align: center;
      padding: 20px;
    }

    h1 {
      color: #6a1b9a;
    }

    form {
      background-color: #ffffffcc;
      padding: 20px;
      border-radius: 12px;
      box-shadow: 0 4px 8px rgba(0,0,0,0.1);
      max-width: 400px;
      width: 100%;
    }

    input, textarea {
      width: 100%;
      padding: 10px;
      margin: 10px 0;
      border: 1px solid #ddd;
      border-radius: 8px;
      font-size: 16px;
    }

    button {
      background-color: #f48fb1;
      color: white;
      border: none;
      padding: 10px 20px;
      border-radius: 8px;
      font-size: 16px;
      cursor: pointer;
    }

    .balloon {
      position: absolute;
      width: 40px;
      height: 60px;
      background-color: #ffccbc;
      border-radius: 50% 50% 50% 50%;
      animation: float 6s infinite ease-in-out;
    }

    @keyframes float {
      0% { transform: translateY(100vh); }
      100% { transform: translateY(-100px); }
    }

    #greeting {
      margin-top: 20px;
      font-size: 20px;
      color: #4a148c;
    }
  </style>
</head>
<body>

  <h1>🎉 Doğum Günü Kutlaması 🎉</h1>

  <form onsubmit="showGreeting(event)">
    <input type="text" id="name" placeholder="Adını yaz..." required>
    <textarea id="message" placeholder="Mesajını yaz..." required></textarea>
    <button type="submit">Gönder</button>
  </form>

  <div id="greeting"></div>

  <!-- Balonlar -->
  <div class="balloon" style="left: 10%; animation-delay: 0s;"></div>
  <div class="balloon" style="left: 30%; animation-delay: 2s;"></div>
  <div class="balloon" style="left: 50%; animation-delay: 4s;"></div>
  <div class="balloon" style="left: 70%; animation-delay: 1s;"></div>
  <div class="balloon" style="left: 90%; animation-delay: 3s;"></div>

  <script>
    function showGreeting(e) {
      e.preventDefault();
      const name = document.getElementById("name").value;
      const message = document.getElementById("message").value;
      document.getElementById("greeting").innerHTML = 🎂 <strong>${name}</strong>, doğum günün kutlu olsun!<br><em>${message}</em>;
    }
  </script>

</body>
</html>
