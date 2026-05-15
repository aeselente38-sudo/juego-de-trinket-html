<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Aventura xd</title>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=VT323&family=Share+Tech+Mono&display=swap');

    * { margin: 0; padding: 0; box-sizing: border-box; }

    body {
      background: #1a0a2e;
      color: #e0d7ff;
      font-family: 'Share Tech Mono', monospace;
      font-size: 15px;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      padding: 20px;
    }

    h1 {
      font-family: 'VT323', monospace;
      font-size: 2.5rem;
      color: #ffd700;
      text-shadow: 0 0 10px #ffaa00;
      margin-bottom: 10px;
      letter-spacing: 2px;
    }

    #terminal {
      background: #0d0620;
      border: 2px solid #5a3fa0;
      border-radius: 8px;
      width: 100%;
      max-width: 680px;
      padding: 20px;
      min-height: 300px;
      max-height: 420px;
      overflow-y: auto;
      margin-bottom: 16px;
      box-shadow: 0 0 30px #3b1f7a55;
    }

    .linea {
      margin: 3px 0;
      line-height: 1.6;
      animation: aparecer 0.2s ease;
    }
    @keyframes aparecer {
      from { opacity: 0; transform: translateX(-6px); }
      to   { opacity: 1; transform: translateX(0); }
    }

    .amarillo  { color: #ffd700; }
    .verde     { color: #7fff7f; }
    .rojo      { color: #ff6b6b; }
    .morado    { color: #c97aff; }
    .cyan      { color: #7feeff; }
    .blanco    { color: #ffffff; }

    #zona-input {
      display: flex;
      gap: 10px;
      width: 100%;
      max-width: 680px;
    }

    #entrada {
      flex: 1;
      background: #0d0620;
      border: 2px solid #5a3fa0;
      border-radius: 6px;
      color: #e0d7ff;
      font-family: 'Share Tech Mono', monospace;
      font-size: 15px;
      padding: 10px 14px;
      outline: none;
      transition: border-color 0.2s;
    }
    #entrada:focus { border-color: #c97aff; }
    #entrada::placeholder { color: #554477; }

    button {
      background: #5a3fa0;
      border: none;
      border-radius: 6px;
      color: #fff;
      font-family: 'VT323', monospace;
      font-size: 1.3rem;
      padding: 10px 20px;
      cursor: pointer;
      transition: background 0.2s, transform 0.1s;
    }
    button:hover  { background: #7b5cc4; }
    button:active { transform: scale(0.96); }

    #barra-vida {
      width: 100%;
      max-width: 680px;
      display: flex;
      gap: 20px;
      margin-bottom: 12px;
      font-family: 'VT323', monospace;
      font-size: 1.2rem;
    }
    .stat { color: #c97aff; }
    .stat span { color: #ffd700; }
  </style>
</head>
<body>

<h1> Aventura XDD</h1>

<div id="barra-vida">
  <div class="stat"> Vidas: <span id="ui-vidas">3</span></div>
  <div class="stat"> Vida Jefe: <span id="ui-jefe">—</span></div>
</div>

<div id="terminal"></div>

<div id="zona-input">
  <input id="entrada" type="text" placeholder="Escribe tu respuesta y presiona Enter..." autocomplete="off">
  <button onclick="enviar()">▶ Enviar</button>
</div>

<script>
  // ── Estado del juego ──────────────────────────────────────────
  const Estado = {
    INICIO: 'inicio',
    NIVEL3: 'nivel3',
    BATALLA: 'batalla',
    FIN: 'fin'
  };

  let estado = Estado.INICIO;
  let vidasJugador = 3;
  let vidaJefe = 10;
  let esperandoEnter = false;

  // ── Utilidades ────────────────────────────────────────────────
  const terminal = document.getElementById('terminal');
  const entrada  = document.getElementById('entrada');
  const uiVidas  = document.getElementById('ui-vidas');
  const uiJefe   = document.getElementById('ui-jefe');

  function print(texto, clase = '') {
    const div = document.createElement('div');
    div.className = 'linea ' + clase;
    div.textContent = texto;
    terminal.appendChild(div);
    terminal.scrollTop = terminal.scrollHeight;
  }

  function dado() { return Math.floor(Math.random() * 6) + 1; }

  function actualizarUI() {
    uiVidas.textContent = vidasJugador;
    uiJefe.textContent  = estado === Estado.BATALLA ? vidaJefe : '—';
  }

  // ── Inicio ────────────────────────────────────────────────────
  function iniciar() {
    print('¡😭Un ratonXd', 'amarillo');
    print('');
    print('🌟 ¡Estás en el nivel 3!', 'amarillo');
    print(' ¡Un plato salvaje bloquea tu camino!', 'rojo');
    print('¿Quieres luchar épicamente o huir épicamente?', 'blanco');
    print('→ Escribe:  luchar  o  huir', 'morado');
    estado = Estado.NIVEL3;
  }

  // ── Nivel 3: dragón ───────────────────────────────────────────
  function procesarNivel3(texto) {
    if (texto === 'luchar') {
      print('');
      print('✨ ¡Derrotaste al dr', 'verde');
      print('');
      print('🌟 ¡Estás en el nivel 4!', 'amarillo');
      print('👑 Batalla final: ¡Aparece el Heco Oscuro!', 'morado');
      print('');
      print('Presiona Enter (o escribe algo) para atacar al jefe...', 'cyan');
      estado = Estado.BATALLA;
      actualizarUI();
    } else if (texto === 'huir') {
      print('');
      print('💨 ¡Intentaste huir... pero el pavo te persigue!', 'rojo');
      print('¿Quieres luchar épicamente o huir épicamente?', 'blanco');
      print('→ Escribe:  luchar  o  huir', 'morado');
    } else {
      print('⚠️  Escribe "luchar" o "huir"', 'rojo');
    }
  }

  // ── Nivel 4: batalla ─────────────────────────────────────────
  function procesarBatalla() {
    if (vidaJefe <= 0 || vidasJugador <= 0) return;

    print('Presiona Enter para atacar al jefe...', 'cyan');
    const tj = dado();
    const th = dado();

    print(` Tu atacke: ${tj}`, 'blanco');
    print(` Tirada del xd: ${th}`, 'blanco');

    if (tj > th) {
      vidaJefe = Math.max(0, vidaJefe - 2);
      print(`✨ ¡Golpeas al hec Vida del jefe: ${vidaJefe}`, 'verde');
    } else if (tj < th) {
      vidasJugador--;
      print(` ¡El hec te golpea! Tus vidas: ${vidasJugador}`, 'rojo');
    } else {
      print('🤝 ¡Empate!  otra vez.', 'morado');
    }

    actualizarUI();
    print('');

    if (vidaJefe <= 0) {
      print('🏆 ¡VICTORIA! ¡Derrotaste al kasOscuro!', 'amarillo');
      print('🌟 ¡Eres el héroe del reino!', 'amarillo');
      estado = Estado.FIN;
      entrada.disabled = true;
    } else if (vidasJugador <= 0) {
      print(' Te has quedado sin vidas...', 'rojo');
      print('Fin del juego. La xd desaparece...', 'morado');
      estado = Estado.FIN;
      entrada.disabled = true;
    } else {
      print('Presiona Enter (o escribe algo) para atacar al jefe...', 'cyan');
    }
  }

  // ── Entrada del usuario ───────────────────────────────────────
  function enviar() {
    const texto = entrada.value.trim().toLowerCase();
    entrada.value = '';

    if (estado === Estado.NIVEL3) {
      procesarNivel3(texto);
    } else if (estado === Estado.BATALLA) {
      procesarBatalla();
    }
  }

  entrada.addEventListener('keydown', e => {
    if (e.key === 'Enter') enviar();
  });

  // ── Arrancar ──────────────────────────────────────────────────
  iniciar();
  actualizarUI();
  entrada.focus();
</script>
</body>
</html>
