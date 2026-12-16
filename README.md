# hackaton
#project for MIREA
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Game Arena — локальная платформа киберспортивных турниров">
  <title>Game Arena — киберспортивные турниры</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header class="topbar">
    <a class="brand" href="#"><span class="brand-mark">GA</span><span>GAME<span class="accent">ARENA</span></span></a>
    <nav>
      <a href="#tournaments">Турниры</a>
      <a href="#register">Регистрация</a>
      <a href="#players">Участники</a>
      <a href="#rating">Рейтинг</a>
    </nav>
    <span class="status"><i></i> Платформа активна</span>
  </header>

  <main>
    <section class="hero">
      <div class="hero-copy">
        <p class="eyebrow">КИБЕРСПОРТИВНАЯ ПЛАТФОРМА</p>
        <h1>ИГРАЙ.<br><span class="accent">ПОБЕЖДАЙ.</span><br>ЗАБИРАЙ ТОП.</h1>
        <p class="hero-text">Участвуй в турнирах, собирай команду и поднимайся в рейтинге Game Arena.</p>
        <a class="primary-btn" href="#tournaments">Смотреть турниры <span>↘</span></a>
      </div>
      <div class="hero-art" aria-label="Декоративная игровая графика">
        <div class="orbit orbit-one"></div><div class="orbit orbit-two"></div>
        <div class="crosshair">✛</div><div class="hero-symbol">GA</div>
        <div class="floating-tag tag-top">LEVEL UP</div>
        <div class="floating-tag tag-bottom">#PLAY TO WIN</div>
      </div>
      <div class="hero-bottom"><span>01 / 04</span><span>ТВОЯ АРЕНА НАЧИНАЕТСЯ ЗДЕСЬ</span><span>SCROLL ↓</span></div>
    </section>
    <section class="section" id="tournaments">
      <div class="section-heading">
        <div><p class="eyebrow">ВЫБИРАЙ СВОЙ ВЫЗОВ</p><h2>АКТИВНЫЕ <span class="accent">ТУРНИРЫ</span></h2></div>
        <span class="counter" id="tournamentCount">03 ТУРНИРА</span>
      </div>
      <div class="tournament-grid" id="tournamentList"></div>
    </section>
    <section class="section register-section" id="register">
      <div class="section-heading">
        <div><p class="eyebrow">НЕ СМОТРИ СО СТОРОНЫ</p><h2>СОБЕРИ <span class="accent">КОМАНДУ</span></h2></div>
        <span class="counter">ЗАЯВКА / 01</span>
      </div>
      <div class="register-layout">
        <div class="register-info">
          <div class="big-number">01<span>/03</span></div>
          <h3>ТВОЙ ПУТЬ<br>К ПОБЕДЕ</h3>
          <p>Заполни форму, выбери турнир и добавь капитана команды. Заявка появится в таблице участников.</p>
          <ul><li>Быстрая регистрация</li><li>Список команд в одном месте</li><li>Прозрачный рейтинг</li></ul>
        </div>
        <form id="teamForm" class="team-form">
          <label>Название команды<input name="team" id="teamName" maxlength="28" placeholder="Например, Cyber Wolves" required></label>
          <label>Капитан команды<input name="captain" id="captainName" maxlength="28" placeholder="Имя капитана" required></label>
          <label>Игра<select name="game" id="gameSelect" required>
            <option value="">Выберите игру</option>
            <option>Counter-Strike 2</option><option>Dota 2</option><option>Valorant</option><option>League of Legends</option>
          </select></label>
          <label>Турнир<select name="tournament" id="tournamentSelect" required></select></label>
          <button class="primary-btn submit-btn" type="submit">ЗАРЕГИСТРИРОВАТЬ КОМАНДУ <span>→</span></button>
          <p class="form-message" id="formMessage" role="status"></p>
        </form>
      </div>
    </section>
    <section class="section" id="players">
      <div class="section-heading">
        <div><p class="eyebrow">КТО В ИГРЕ</p><h2>ТАБЛИЦА <span class="accent">УЧАСТНИКОВ</span></h2></div>
        <span class="counter" id="teamCount">0 КОМАНД</span>
      </div>
      <div class="table-wrap">
        <table>
          <thead><tr><th>#</th><th>КОМАНДА</th><th>КАПИТАН</th><th>ИГРА</th><th>ТУРНИР</th><th>ОЧКИ</th></tr></thead>
          <tbody id="teamTable"></tbody>
        </table>
        <div class="empty-state" id="emptyState">Пока нет зарегистрированных команд. Стань первым участником!</div>
      </div>
    </section>
    <section class="section rating-section" id="rating">
      <div class="section-heading">
        <div><p class="eyebrow">ДОКАЖИ СВОЁ МАСТЕРСТВО</p><h2>ТОП <span class="accent">РЕЙТИНГ</span></h2></div>
        <span class="counter">LIVE / LOCAL</span>
      </div>
      <div class="rating-layout">
        <div class="rating-feature"><span class="trophy">♛</span><p class="eyebrow">ЛИДЕР ТАБЛИЦЫ</p><h3 id="leaderName">ПОКА НЕТ ЛИДЕРА</h3><p id="leaderPoints">Зарегистрируй команду, чтобы начать рейтинг.</p></div>
        <div class="rating-list" id="ratingList"><p class="empty-rating">Рейтинг появится после регистрации команд.</p></div>
      </div>
      <p class="note">* Данные сохраняются в браузере на этом компьютере. Очки в демонстрационной версии можно изменить в коде.</p>
    </section>
  </main>
  <footer><a class="brand" href="#"><span class="brand-mark">GA</span><span>GAME<span class="accent">ARENA</span></span></a><span>ЛОКАЛЬНЫЙ ПРОТОТИП · 2026</span><a href="#top">НАВЕРХ ↑</a></footer>
  <script src="script.js">
 </script>
</body>
</html>
