<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Game Arena — локальная платформа киберспортивных турниров">
  <title>Game Arena — киберспортивные турниры</title>
  <link rel="stylesheet" href="style.css">
</head>
<body id="top">
  <header class="topbar">
    <a class="brand" href="#"><span class="brand-mark">GA</span><span>GAME<span class="accent">ARENA</span></span></a>
    <nav>
      <a href="#tournaments">Турниры</a>
      <a href="#register">Регистрация</a>
      <a href="#players">Участники</a>
      <a href="#bracket">Сетка</a>
      <a href="#rating">Рейтинг</a>
    </nav>
    <div class="topbar-actions">
      <span class="status"><i></i> Платформа активна</span>
      <button type="button" class="admin-trigger" id="openAdminBtn">АДМИН-ПАНЕЛЬ</button>
    </div>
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
    <section class="section bracket-section" id="bracket">
      <div class="section-heading">
        <div>
          <p class="eyebrow">ТУРНИРНАЯ ДИСТАНЦИЯ</p>
          <h2>СЕТКА <span class="accent">ТУРНИРА</span></h2>
        </div>
        <span class="counter" id="bracketTournamentLabel">НЕ ВЫБРАНА</span>
      </div>
      <div id="bracketView" class="bracket-view">
        <p class="empty-rating">Сетка появится после того, как организатор создаст её в админ-панели.</p>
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
      <p class="note">* Данные сохраняются в браузере на этом компьютере. Управлять турнирами, сеткой и очками можно через админ-панель.</p>
    </section>
    <!-- АДМИН-ПАНЕЛЬ -->
    <section class="section admin-section" id="adminPanel" hidden>
      <div class="section-heading">
        <div>
          <p class="eyebrow">УПРАВЛЕНИЕ ПЛАТФОРМОЙ</p>
          <h2>АДМИН <span class="accent">ПАНЕЛЬ</span></h2>
        </div>
        <div class="admin-header-controls">
          <button type="button" class="ghost-btn" id="resetDemoBtn">СБРОСИТЬ ДЕМО</button>
          <button type="button" class="ghost-btn" id="closeAdminBtn">ЗАКРЫТЬ ✕</button>
        </div>
      </div>
      <div id="adminAuthBox" class="admin-auth-box">
        <p class="eyebrow">ДОСТУП ОРГАНИЗАТОРА</p>
        <h3>ВВЕДИТЕ PIN-КОД АДМИНИСТРАТОРА</h3>
        <p class="admin-subtext">По умолчанию для локального прототипа установлен PIN: <strong>1234</strong></p>
        <form id="adminAuthForm" class="admin-auth-form">
          <input type="password" id="adminPinInput" maxlength="12" placeholder="Введите PIN (1234)" required>
          <button type="submit" class="primary-btn">ВОЙТИ <span>→</span></button>
        </form>
        <p class="form-message" id="adminAuthMessage" role="status"></p>
      </div>
      <div id="adminWorkspace" class="admin-workspace" hidden>
        <!-- Блок 1: Турниры -->
        <div class="admin-card">
          <div class="admin-card-head">
            <h3>ТУРНИРЫ</h3>
            <span class="counter" id="adminTournamentBadge">0</span>
          </div>
          <form id="tournamentForm" class="admin-form">
            <input type="hidden" id="editTournamentId">
            <label>Название турнира
              <input id="tName" maxlength="32" placeholder="Например, WINTER CUP" required>
            </label>
            <label>Игра
              <input id="tGame" maxlength="32" placeholder="Например, Counter-Strike 2" required>
            </label>
            <label>Формат / тип
              <input id="tType" maxlength="28" placeholder="TACTICAL SHOOTER" required>
            </label>
            <label>Дата проведения
              <input id="tDate" maxlength="28" placeholder="15 января 2027" required>
            </label>
            <label>Макс. команд
              <input type="number" id="tTeams" min="2" max="128" value="16" required>
            </label>
            <label>Призовой фонд
              <input id="tPrize" maxlength="24" placeholder="15 000 ₽" required>
            </label>
            <label>Иконка
              <select id="tIcon">
                <option value="⌖">⌖ Прицел</option>
                <option value="◈">◈ Ромб</option>
                <option value="✦">✦ Звезда</option>
                <option value="⚡">⚡ Молния</option>
                <option value="♛">♛ Корона</option>
              </select>
            </label>
            <div class="admin-form-actions">
              <button type="submit" class="primary-btn" id="saveTournamentBtn">ДОБАВИТЬ ТУРНИР</button>
              <button type="button" class="ghost-btn" id="cancelEditTournamentBtn" hidden>ОТМЕНА</button>
            </div>
          </form>
          <div class="admin-list" id="adminTournamentList"></div>
        </div>
        <!-- Блок 2: Команды и очки -->
        <div class="admin-card">
          <div class="admin-card-head">
            <h3>КОМАНДЫ И ОЧКИ</h3>
            <span class="counter" id="adminTeamBadge">0</span>
          </div>
          <p class="admin-subtext">Меняйте очки команд — рейтинг на главной странице обновится сразу.</p>
          <div class="admin-list" id="adminTeamList"></div>
        </div>
        <!-- Блок 3: Турнирная сетка -->
        <div class="admin-card admin-card-wide">
          <div class="admin-card-head">
            <h3>ТУРНИРНАЯ СЕТКА</h3>
            <span class="counter">SINGLE ELIMINATION</span>
          </div>
          <p class="admin-subtext">Выберите турнир, сформируйте пары из зарегистрированных команд и отмечайте победителей матчей.</p>
          <div class="bracket-controls">
            <label>Турнир для сетки
              <select id="bracketTournamentSelect"></select>
            </label>
            <div class="bracket-actions">
              <button type="button" class="primary-btn" id="generateBracketBtn">СФОРМИРОВАТЬ СЕТКУ</button>
              <button type="button" class="ghost-btn" id="clearBracketBtn">ОЧИСТИТЬ СЕТКУ</button>
            </div>
          </div>
          <div id="adminBracketEditor" class="admin-bracket-editor"></div>
        </div>
      </div>
    </section>
  </main>

  <footer><a class="brand" href="#"><span class="brand-mark">GA</span><span>GAME<span class="accent">ARENA</span></span></a><span>ЛОКАЛЬНЫЙ ПРОТОТИП · 2026</span><a href="#top">НАВЕРХ ↑</a></footer>
  <script src="script.js"></script>
</body>
</html>
