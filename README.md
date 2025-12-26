<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>MySchedule | Aplikasi Jadwal Kuliah</title>

  <!-- CSS -->
  <link rel="stylesheet" href="css/style.css">
</head>
<body>

  <!-- HEADER -->
  <header class="header">
    <div class="header-left">
      <h1>MySchedule</h1>
    </div>
    <div class="header-right">
      <span class="user-name">Ni Made Saima Likitha</span>
      <button class="btn logout">Logout</button>
    </div>
  </header>

  <!-- CONTAINER -->
  <div class="container">

    <!-- SIDEBAR -->
    <aside class="sidebar">
      <nav>
        <ul>
          <li><a href="#/">Beranda</a></li>
          <li><a href="#/jadwal">Jadwal Kuliah</a></li>
          <li><a href="#/kalender">Kalender</a></li>
          <li><a href="#/profil">Profil</a></li>
        </ul>
      </nav>
    </aside>

    <!-- MAIN CONTENT -->
    <main id="app-content" class="content">
      <!-- Konten SPA akan dirender oleh JavaScript -->
    </main>

  </div>

  <!-- FOOTER -->
  <footer class="footer">
    <p>© 2025 MySchedule | Frontend SPA</p>
  </footer>

  <!-- JAVASCRIPT -->
  <script src="js/app.js"></script>
  <script src="js/router.js"></script>
</body>
</html>
