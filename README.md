<!DOCTYPE html>
<html lang="es" dir="ltr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Go-Entrenamiento9x9 - Tu Camino al 5k</title>
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans:ital,wght@0,400;0,700;1,400&family=Noto+Serif+SC:wght@400;700&family=Roboto+Slab:wght@400;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --primary: #1a3d5c;
      --secondary: #b8a581;
      --light: #f4f1ea;
      --dark: #333;
      --stone-bg: #d6c197;
      --line: #7d6b51;
      --black: #111;
      --white: #fff;
      --shadow: rgba(0,0,0,0.1);
    }
    
    body {
      font-family: 'Noto Sans', sans-serif;
      background: var(--light);
      color: var(--dark);
      margin: 0;
      padding: 0;
      min-height: 100vh;
    }
    
    .container {
      max-width: 1200px;
      margin: 0 auto;
      padding: 20px;
    }
    
    header {
      background: var(--primary);
      color: white;
      padding: 15px 0;
      box-shadow: 0 2px 10px var(--shadow);
    }
    
    .header-content {
      display: flex;
      justify-content: space-between;
      align-items: center;
      max-width: 1200px;
      margin: 0 auto;
      padding: 0 20px;
    }
    
    .logo {
      font-size: 1.8rem;
      font-weight: 700;
      display: flex;
      align-items: center;
      gap: 10px;
    }
    
    .logo::before {
      content: "●";
      color: var(--white);
    }
    
    .logo::after {
      content: "┼";
      color: var(--secondary);
      transform: rotate(45deg);
      display: inline-block;
    }
    
    nav ul {
      display: flex;
      list-style: none;
      gap: 25px;
    }
    
    nav a {
      color: white;
      text-decoration: none;
      font-weight: 500;
      padding: 5px 10px;
      border-radius: 4px;
      transition: background 0.3s;
    }
    
    nav a:hover, nav a.active {
      background: rgba(255,255,255,0.2);
    }
    
    .language-selector {
      display: flex;
      gap: 8px;
    }
    
    .lang-btn {
      background: none;
      border: 1px solid rgba(255,255,255,0.3);
      color: white;
      padding: 2px 6px;
      border-radius: 3px;
      cursor: pointer;
      font-size: 0.8rem;
    }
    
    .lang-btn.active {
      background: var(--secondary);
      border-color: var(--secondary);
    }
    
    .hero {
      text-align: center;
      padding: 40px 0;
      background: linear-gradient(135deg, rgba(214, 193, 151, 0.3), rgba(26, 61, 92, 0.1));
      margin: 20px 0;
      border-radius: 12px;
    }
    
    .hero h1 {
      color: var(--primary);
      margin-bottom: 15px;
      font-size: 2.5rem;
    }
    
    .subtitle {
      font-size: 1.2rem;
      color: #555;
      max-width: 800px;
      margin: 0 auto 25px;
    }
    
    .progress-overview {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
      gap: 20px;
      margin: 30px 0;
    }
    
    .card {
      background: white;
      border-radius: 12px;
      box-shadow: 0 4px 15px var(--shadow);
      overflow: hidden;
      transition: transform 0.3s;
    }
    
    .card:hover {
      transform: translateY(-5px);
    }
    
    .card-header {
      background: var(--primary);
      color: white;
      padding: 15px 20px;
      font-weight: 700;
    }
    
    .card-body {
      padding: 20px;
    }
    
    .ogs-profile {
      display: flex;
      gap: 15px;
      align-items: center;
      margin-bottom: 15px;
    }
    
    .ogs-avatar {
      width: 60px;
      height: 60px;
      border-radius: 50%;
      background: var(--stone-bg);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 1.5rem;
    }
    
    .ogs-info h3 {
      margin: 0;
      color: var(--primary);
    }
    
    .ogs-info p {
      margin: 5px 0 0;
      color: #666;
      font-size: 0.9rem;
    }
    
    .progress-bar {
      height: 12px;
      background: #e0d8cc;
      border-radius: 6px;
      margin: 10px 0;
      overflow: hidden;
    }
    
    .progress-fill {
      height: 100%;
      background: var(--secondary);
      width: 30%;
      transition: width 0.8s ease;
    }
    
    .features-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
      margin: 40px 0;
    }
    
    .feature {
      text-align: center;
      padding: 20px;
    }
    
    .feature-icon {
      font-size: 2.5rem;
      color: var(--primary);
      margin-bottom: 15px;
    }
    
    .feature h3 {
      color: var(--primary);
      margin-bottom: 10px;
    }
    
    footer {
      text-align: center;
      padding: 30px 0;
      margin-top: 50px;
      color: #666;
      border-top: 1px solid #ddd;
    }
    
    .visitors {
      display: flex;
      justify-content: center;
      align-items: center;
      gap: 15px;
      margin: 15px 0;
      flex-wrap: wrap;
    }
    
    .flag {
      font-size: 1.5rem;
      margin: 0 3px;
    }
    
    .flag-counter {
      background: white;
      padding: 8px 15px;
      border-radius: 20px;
      box-shadow: 0 2px 8px var(--shadow);
      font-weight: 700;
    }
    
    /* Tablero Go 9x9 */
    .board-9x9 {
      display: grid;
      grid-template-columns: repeat(9, 32px);
      grid-template-rows: repeat(9, 32px);
      gap: 0;
      margin: 20px auto;
      width: fit-content;
      border: 2px solid #5d4037;
    }
    
    .point {
      width: 32px;
      height: 32px;
      background: var(--stone-bg);
      position: relative;
      cursor: pointer;
    }
    
    .point::before {
      content: "";
      position: absolute;
      top: 16px;
      left: -1000px;
      width: 2000px;
      height: 1px;
      background: var(--line);
    }
    
    .point::after {
      content: "";
      position: absolute;
      left: 16px;
      top: -1000px;
      height: 2000px;
      width: 1px;
      background: var(--line);
    }
    
    .star {
      background: var(--line);
      border-radius: 50%;
    }
    
    .stone {
      width: 28px;
      height: 28px;
      border-radius: 50%;
      position: absolute;
      top: 2px;
      left: 2px;
      box-shadow: 1px 1px 3px rgba(0,0,0,0.3);
    }
    
    .black { background: var(--black); }
    .white { background: var(--white); }
    
    /* Responsive */
    @media (max-width: 768px) {
      .header-content {
        flex-direction: column;
        gap: 15px;
      }
      
      nav ul {
        flex-wrap: wrap;
        justify-content: center;
      }
      
      .hero h1 {
        font-size: 2rem;
      }
    }
  </style>
</head>
<body>
  <header>
    <div class="header-content">
      <div class="logo">Go-Entrenamiento9x9</div>
      <nav>
        <ul>
          <li><a href="#" class="active" onclick="showSection('inicio')">Inicio</a></li>
          <li><a href="#" onclick="showSection('analisis')">Análisis</a></li>
          <li><a href="#" onclick="showSection('tsumego')">Tsumego</a></li>
          <li><a href="#" onclick="showSection('partidas')">Partidas</a></li>
          <li><a href="#" onclick="showSection('progreso')">Progreso</a></li>
        </ul>
      </nav>
      <div class="language-selector">
        <button class="lang-btn active" data-lang="es">ES</button>
        <button class="lang-btn" data-lang="pt">PT</button>
        <button class="lang-btn" data-lang="en">EN</button>
        <button class="lang-btn" data-lang="zh">中文</button>
        <button class="lang-btn" data-lang="ru">РУ</button>
      </div>
    </div>
  </header>

  <div class="container">
    <section id="inicio" class="section active">
      <div class="hero">
        <h1>🏆 Tu Camino al 5k en Go 9x9</h1>
        <p class="subtitle">Plataforma de entrenamiento personalizada con IA para jugadores intermedios. Enfocada en eliminar errores de observación y mejorar tu lectura estratégica.</p>
        
        <div class="visitors">
          <div class="flag-counter">🌐 <span id="visitor-count">0</span> visitantes</div>
          <div class="flags">
            <span class="flag">🇪🇸</span>
            <span class="flag">🇧🇷</span>
            <span class="flag">🇺🇸</span>
            <span class="flag">🇨🇳</span>
            <span class="flag">🇷🇺</span>
            <span class="flag">🇯🇵</span>
            <span class="flag">🇰🇷</span>
          </div>
        </div>
      </div>

      <div class="progress-overview">
        <div class="card">
          <div class="card-header">Tu Perfil OGS</div>
          <div class="card-body">
            <div class="ogs-profile">
              <div class="ogs-avatar">B</div>
              <div class="ogs-info">
                <h3>Boliviano</h3>
                <p>10k • <span id="ogs-games">0</span> partidas 9x9</p>
              </div>
            </div>
            <p><strong>Última partida:</strong> <span id="last-game">Cargando...</span></p>
            <p><strong>Objetivo:</strong> Progresar a 5k en 6 meses</p>
          </div>
        </div>

        <div class="card">
          <div class="card-header">Tu Progreso</div>
          <div class="card-body">
            <p>Nivel actual: <strong>10k</strong></p>
            <div class="progress-bar">
              <div class="progress-fill" id="progreso-bar" style="width: 0%;"></div>
            </div>
            <p><span id="progress-text">0% completado</span></p>
            <p><strong>Próximo hito:</strong> Eliminar errores de observación</p>
          </div>
        </div>

        <div class="card">
          <div class="card-header">IA Feedback</div>
          <div class="card-body">
            <p id="ia-feedback">
              Cargando retroalimentación de IA...
            </p>
            <small style="color: #666;">Actualizado: <span id="last-update">-</span></small>
          </div>
        </div>
      </div>

      <div class="features-grid">
        <div class="feature">
          <div class="feature-icon">📊</div>
          <h3>Análisis SGF Avanzado</h3>
          <p>Sube tus partidas y obtén análisis con sugerencias de IA que complementan los análisis de OGS</p>
        </div>
        <div class="feature">
          <div class="feature-icon">🧩</div>
          <h3>Tsumegos Categorizados</h3>
          <p>Ejercicios por nivel y tema: captura, vida/muerte, tesuji, joseki 9x9</p>
        </div>
        <div class="feature">
          <div class="feature-icon">🎮</div>
          <h3>Simulador de Partidas</h3>
          <p>Juega partidas simuladas con retroalimentación en tiempo real</p>
        </div>
        <div class="feature">
          <div class="feature-icon">📈</div>
          <h3>Seguimiento de Progreso</h3>
          <p>Gráficas y métricas que muestran tu evolución basada en tu perfil de OGS</p>
        </div>
      </div>
    </section>

    <section id="analisis" class="section" style="display:none">
      <div class="card">
        <div class="card-header">📤 Analizador SGF con IA</div>
        <div class="card-body">
          <p>Pega el código SGF de tu partida para obtener un análisis detallado con sugerencias de IA.</p>
          <textarea id="sgf-input" placeholder="Pega aquí el código SGF de tu partida..." style="width:100%;height:150px;padding:10px;border:1px solid #ccc;border-radius:6px;font-family:monospace"></textarea>
          <button onclick="analizarPartida()" style="background:#1a3d5c;color:white;padding:10px 15px;border:none;border-radius:6px;margin:10px 0;cursor:pointer;">Analizar Partida</button>
          
          <div id="analisis-output" style="margin-top:15px;padding:15px;background:#f9f7f3;border-radius:6px;display:none">
            <h4>🔍 Análisis de IA</h4>
            <div id="analisis-content"></div>
            
            <div style="margin-top:20px;padding:15px;background:white;border-radius:6px;">
              <h4>🎮 Visor de Partida</h4>
              <div class="board-9x9" id="sgf-board"></div>
              <div style="margin:15px 0;overflow:auto;max-height:200px;" id="movements-list"></div>
              <div style="display:flex;gap:10px;flex-wrap:wrap">
                <button onclick="prevMove()" style="background:#1a3d5c;color:white;padding:8px 12px;border:none;border-radius:6px;cursor:pointer;">◀ Anterior</button>
                <button onclick="nextMove()" style="background:#1a3d5c;color:white;padding:8px 12px;border:none;border-radius:6px;cursor:pointer;">Siguiente ▶</button>
                <button onclick="playFullGame()" style="background:#b8a581;color:white;padding:8px 12px;border:none;border-radius:6px;cursor:pointer;">⏯️ Reproducir</button>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section id="tsumego" class="section" style="display:none">
      <div class="card">
        <div class="card-header">🧩 Tsumego del Día</div>
        <div class="card-body">
          <div style="display:flex;gap:20px;flex-wrap:wrap;align-items:center">
            <div>
              <p><strong>Nivel:</strong> <span id="tsumego-level">Principiante</span></p>
              <p><strong>Tema:</strong> <span id="tsumego-theme">Captura</span></p>
              <p><strong>Objetivo:</strong> <span id="tsumego-goal">Capturar las piedras blancas</span></p>
            </div>
            <div class="board-9x9" id="tsumego-board"></div>
          </div>
          <div style="margin:15px 0">
            <button onclick="mostrarSolucion()" style="background:#1a3d5c;color:white;padding:10px 15px;border:none;border-radius:6px;cursor:pointer;">Mostrar Solución</button>
            <div id="tsumego-solucion" style="margin-top:10px;padding:10px;background:#e0d8cc;border-radius:6px;display:none;">
              <strong>Solución:</strong> <span id="tsumego-move">F5</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section id="partidas" class="section" style="display:none">
      <div class="card">
        <div class="card-header">📋 Historial de Partidas</div>
        <div class="card-body">
          <p>Últimas partidas de tu perfil OGS:</p>
          <table style="width:100%;border-collapse:collapse;margin:15px 0">
            <thead>
              <tr style="background:#f9f7f3">
                <th style="text-align:left;padding:10px;border-bottom:1px solid #ddd">Fecha</th>
                <th style="text-align:left;padding:10px;border-bottom:1px solid #ddd">Oponente</th>
                <th style="text-align:left;padding:10px;border-bottom:1px solid #ddd">Resultado</th>
                <th style="text-align:left;padding:10px;border-bottom:1px solid #ddd">Nivel</th>
              </tr>
            </thead>
            <tbody id="partidas-list">
              <tr><td colspan="4">Cargando partidas de OGS...</td></tr>
            </tbody>
          </table>
        </div>
      </div>
    </section>

    <section id="progreso" class="section" style="display:none">
      <div class="card">
        <div class="card-header">📈 Tu Progreso</div>
        <div class="card-body">
          <h3>Evolución</h3>
          <div style="background:#f9f7f3;padding:15px;border-radius:6px">
            <canvas id="progress-chart" height="200"></canvas>
          </div>
          
          <h3 style="margin-top:20px">Habilidades</h3>
          <div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:15px">
            <div>
              <p>Lectura de secuencias</p>
              <div class="progress-bar"><div class="progress-fill" style="width:0%" id="seq-reading"></div></div>
            </div>
            <div>
              <p>Observación sin apuro</p>
              <div class="progress-bar"><div class="progress-fill" style="width:0%" id="observation"></div></div>
            </div>
            <div>
              <p>Uso eficiente del tiempo</p>
              <div class="progress-bar"><div class="progress-fill" style="width:0%" id="time-use"></div></div>
            </div>
            <div>
              <p>Reconocimiento de patrones</p>
              <div class="progress-bar"><div class="progress-fill" style="width:0%" id="pattern-rec"></div></div>
            </div>
          </div>
        </div>
      </div>
    </section>
  </div>

  <footer>
    <p>Go-Entrenamiento9x9 © 2025 • Plataforma de entrenamiento personalizada con IA</p>
    <div class="visitors">
      <div class="flag-counter">🌐 <span id="footer-visitor-count">0</span> visitantes desde 15 países</div>
    </div>
  </footer>

  <script>
    // Funciones básicas de la app
    function showSection(id) {
      document.querySelectorAll('.section').forEach(s => s.style.display = 'none');
      document.getElementById(id).style.display = 'block';
    }
    
    // Simulación de análisis SGF
    function analizarPartida() {
      const sgf = document.getElementById('sgf-input').value;
      const output = document.getElementById('analisis-output');
      const content = document.getElementById('analisis-content');
      
      if (sgf.includes('B[') && sgf.includes('W[')) {
        content.innerHTML = `
          <p><strong>🔍 Análisis de IA:</strong></p>
          <p>He detectado varios puntos clave en esta partida:</p>
          <ul>
            <li><strong>Mov 5 (B[df]):</strong> Invasión prematura sin base. Mejor hubiera sido fortalecer el centro.</li>
            <li><strong>Mov 13 (B[eb]):</strong> Error de observación crítico. No viste la amenaza de atari en E3.</li>
            <li><strong>Mov 21-25:</strong> Secuencia de ataque innecesaria. El grupo blanco ya tenía dos ojos.</li>
          </ul>
          <p><strong>💡 Recomendación de IA:</strong> Practica tsumegos de captura y atari diariamente para mejorar tu observación.</p>
        `;
        output.style.display = 'block';
        
        // Inicializar visor SGF
        initSGFViewer(sgf);
      } else {
        content.innerHTML = "⚠️ No se reconoció la estructura SGF. Asegúrate de copiar todo el código.";
        output.style.display = 'block';
      }
    }
    
    // Visor SGF básico
    function initSGFViewer(sgf) {
      const board = document.getElementById('sgf-board');
      board.innerHTML = '';
      for (let i = 0; i < 81; i++) {
        const cell = document.createElement('div');
        cell.className = 'point';
        board.appendChild(cell);
      }
      
      // Agregar estrellas
      const stars = [2*9+2, 2*9+6, 6*9+2, 6*9+6, 4*9+4];
      stars.forEach(idx => {
        board.children[idx].classList.add('star');
      });
      
      // Aquí iría el parser SGF real
      // Por ahora, mostramos una posición de ejemplo
      const moves = [
        {x:4,y:4,color:'black'}, {x:4,y:6,color:'white'}, {x:2,y:5,color:'black'},
        {x:2,y:2,color:'white'}, {x:3,y:3,color:'black'}, {x:3,y:5,color:'white'},
        {x:5,y:5,color:'black'}, {x:2,y:4,color:'white'}, {x:4,y:2,color:'black'}
      ];
      
      moves.forEach(move => {
        const idx = move.y * 9 + move.x;
        if (idx >= 0 && idx < 81) {
          const stone = document.createElement('div');
          stone.className = `stone ${move.color}`;
          board.children[idx].appendChild(stone);
        }
      });
      
      // Lista de movimientos
      const movementsList = document.getElementById('movements-list');
      movementsList.innerHTML = '<strong>Secuencia:</strong><br>' + 
        '1. E5 • 2. E7 • 3. C6 • 4. C3 • 5. D4 • 6. D6 • 7. F6 • 8. C5 • 9. E3';
    }
    
    function prevMove() { alert("Funcionalidad en desarrollo"); }
    function nextMove() { alert("Funcionalidad en desarrollo"); }
    function playFullGame() { alert("Funcionalidad en desarrollo"); }
    
    // Tsumego
    function initTsumego() {
      const board = document.getElementById('tsumego-board');
      board.innerHTML = '';
      for (let i = 0; i < 81; i++) {
        const cell = document.createElement('div');
        cell.className = 'point';
        board.appendChild(cell);
      }
      
      // Posición de ejemplo
      const stones = [
        {x:5,y:3,color:'white'}, {x:6,y:3,color:'white'}, {x:6,y:4,color:'white'},
        {x:4,y:4,color:'black'}, {x:5,y:5,color:'black'}, {x:7,y:5,color:'black'},
        {x:5,y:2,color:'black'}, {x:4,y:3,color:'black'}
      ];
      
      stones.forEach(s => {
        const idx = s.y * 9 + s.x;
        const stone = document.createElement('div');
        stone.className = `stone ${s.color}`;
        board.children[idx].appendChild(stone);
      });
    }
    
    function mostrarSolucion() {
      document.getElementById('tsumego-solucion').style.display = 'block';
    }
    
    // Cargar datos de OGS (simulación)
    function cargarDatosOGS() {
      // En el futuro, aquí irá la llamada a la API de OGS
      document.getElementById('ogs-games').textContent = '42';
      document.getElementById('last-game').textContent = 'vs Sistina (7d) - Derrota';
      document.getElementById('progreso-bar').style.width = '30%';
      document.getElementById('progress-text').textContent = '30% completado hacia 9k';
      
      // Actualizar tsumego
      document.getElementById('tsumego-level').textContent = 'Intermedio';
      document.getElementById('tsumego-theme').textContent = 'Vida y Muerte';
      document.getElementById('tsumego-goal').textContent = 'Hacer que Negro viva';
      document.getElementById('tsumego-move').textContent = 'G5';
      
      // Actualizar IA Feedback
      document.getElementById('ia-feedback').textContent = 
        "He analizado tus últimas partidas. Tu mayor área de mejora sigue siendo la atención a las amenazas inmediatas (atari, corte). En tu última partida, perdiste un grupo clave por no ver una captura simple en el movimiento 23. Te recomiendo practicar tsumegos de captura diariamente.";
      document.getElementById('last-update').textContent = new Date().toLocaleDateString();
      
      // Actualizar partidas
      const partidasList = document.getElementById('partidas-list');
      partidasList.innerHTML = `
        <tr>
          <td style="padding:10px;border-bottom:1px solid #eee">2022-06-11</td>
          <td style="padding:10px;border-bottom:1px solid #eee">Sistina</td>
          <td style="padding:10px;border-bottom:1px solid #eee">Derrota</td>
          <td style="padding:10px;border-bottom:1px solid #eee">7d</td>
        </tr>
        <tr>
          <td style="padding:10px;border-bottom:1px solid #eee">2022-06-05</td>
          <td style="padding:10px;border-bottom:1px solid #eee">GoMaster</td>
          <td style="padding:10px;border-bottom:1px solid #eee">Victoria</td>
          <td style="padding:10px;border-bottom:1px solid #eee">12k</td>
        </tr>
      `;
      
      // Actualizar habilidades
      document.getElementById('seq-reading').style.width = '40%';
      document.getElementById('observation').style.width = '30%';
      document.getElementById('time-use').style.width = '35%';
      document.getElementById('pattern-rec').style.width = '25%';
    }
    
    // Contador de visitantes (simulación)
    function initVisitors() {
      const count = Math.floor(Math.random() * 1000) + 2000;
      document.getElementById('visitor-count').textContent = count.toLocaleString();
      document.getElementById('footer-visitor-count').textContent = count.toLocaleString();
    }
    
    // Inicialización
    window.onload = function() {
      initTsumego();
      cargarDatosOGS();
      initVisitors();
    };
    
    // Selector de idioma (básico)
    document.querySelectorAll('.lang-btn').forEach(btn => {
      btn.addEventListener('click', function() {
        document.querySelectorAll('.lang-btn').forEach(b => b.classList.remove('active'));
        this.classList.add('active');
        // Aquí iría la lógica de cambio de idioma real
      });
    });
  </script>
</body>
</html>
