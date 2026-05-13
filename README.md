<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Mundo Tortuga</title>

  <style>
    body{
      margin:0;
      font-family: Arial, sans-serif;
      background:#b8f2e6;
      color:#033;
    }

    header{
      background:#2e8b57;
      color:white;
      text-align:center;
      padding:30px;
    }

    nav{
      background:#256d45;
      text-align:center;
      padding:10px;
    }

    nav a{
      color:white;
      text-decoration:none;
      margin:15px;
      font-weight:bold;
    }

    .hero{
      text-align:center;
      padding:40px;
    }

    .hero img{
      width:300px;
      border-radius:20px;
      box-shadow:0 0 10px black;
    }

    .info{
      padding:30px;
      text-align:center;
    }

    .cards{
      display:flex;
      justify-content:center;
      gap:20px;
      flex-wrap:wrap;
      padding:20px;
    }

    .card{
      background:white;
      width:250px;
      padding:20px;
      border-radius:15px;
      box-shadow:0 0 10px rgba(0,0,0,0.2);
    }

    footer{
      background:#2e8b57;
      color:white;
      text-align:center;
      padding:15px;
      margin-top:20px;
    }

    button{
      background:#2e8b57;
      color:white;
      border:none;
      padding:12px 20px;
      border-radius:10px;
      cursor:pointer;
      font-size:16px;
    }

    button:hover{
      background:#1f5c3b;
    }
  </style>
</head>

<body>

  <header>
    <h1>🐢 Mundo Tortuga 🐢</h1>
    <p>La mejor página sobre tortugas</p>
  </header>

  <nav>
    <a href="#">Inicio</a>
    <a href="#">Galería</a>
    <a href="#">Especies</a>
    <a href="#">Contacto</a>
  </nav>

  <section class="hero">
    <img src="https://upload.wikimedia.org/wikipedia/commons/5/5f/Green_turtle_swimming_over_coral_reefs_in_Kona.jpg" alt="Tortuga">
    
    <h2>Bienvenido al mundo marino</h2>
    <p>Las tortugas son animales increíbles que viven en océanos y tierra.</p>

    <button onclick="mensaje()">¡Descubre más!</button>
  </section>

  <section class="info">
    <h2>Datos Curiosos</h2>

    <div class="cards">

      <div class="card">
        <h3>🌊 Tortugas Marinas</h3>
        <p>Pueden vivir más de 80 años y nadar miles de kilómetros.</p>
      </div>

      <div class="card">
        <h3>🥬 Alimentación</h3>
        <p>Comen plantas, medusas y pequeños animales marinos.</p>
      </div>

      <div class="card">
        <h3>🌎 Protección</h3>
        <p>Muchas especies están en peligro y necesitan ayuda.</p>
      </div>

    </div>
  </section>

  <footer>
    <p>© 2026 Mundo Tortuga | Página creada por Liz 🐢</p>
  </footer>

  <script>
    function mensaje(){
      alert("¡Las tortugas son increíbles! 🐢");
    }
  </script>

</body>
</html># totuguitas-lindas-.xd
torta
