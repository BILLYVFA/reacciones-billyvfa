[index.html](https://github.com/user-attachments/files/36857095/index.html)
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>BILLYVFA - Sala de Reacciones</title>
  <style>
    :root {
      --bg: #07080a;
      --panel: #0e1014;
      --panel-2: #15181f;
      --border: #ffffff;
      --border-soft: #2a2f3a;
      --accent: #ffe600;
      --accent-dark: #c9b500;
      --silver: #cbd5e1;
      --text: #f8fafc;
      --muted: #94a3b8;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background-color: var(--bg);
      color: var(--text);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      position: relative;
      overflow-x: hidden;
    }

    /* Fondo inspirado en tu referencia: trazos diagonales, amarillo y semitonos */
    body::before {
      content: "";
      position: fixed;
      inset: 0;
      z-index: -1;
      background:
        radial-gradient(circle at 12% 10%, rgba(255, 230, 0, 0.24), transparent 34%),
        radial-gradient(circle at 92% 88%, rgba(255, 230, 0, 0.22), transparent 36%),
        radial-gradient(rgba(255, 255, 255, 0.14) 1.5px, transparent 1.5px),
        linear-gradient(132deg, rgba(255, 230, 0, 0.28) 0%, rgba(255, 230, 0, 0) 18%, rgba(255, 255, 255, 0.08) 50%, rgba(255, 230, 0, 0) 82%, rgba(255, 230, 0, 0.28) 100%),
        var(--bg);
      background-size:
        100% 100%,
        100% 100%,
        16px 16px,
        100% 100%,
        100% 100%;
    }

    /* Barra superior */
    header {
      background: rgba(14, 16, 20, 0.94);
      border-bottom: 2px solid var(--accent);
      padding: 10px 16px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      flex-wrap: wrap;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .brand-dot {
      width: 11px;
      height: 11px;
      background-color: var(--accent);
      border-radius: 50%;
      box-shadow: 0 0 10px var(--accent);
    }

    .brand h1 {
      font-size: 1.1rem;
      font-weight: 800;
      letter-spacing: 0.8px;
      color: var(--accent);
      text-transform: uppercase;
    }

    .brand span {
      font-size: 0.74rem;
      color: var(--silver);
      background: var(--panel-2);
      border: 1px solid var(--border-soft);
      padding: 2px 8px;
      border-radius: 4px;
      text-transform: uppercase;
      font-weight: 600;
    }

    .socials {
      display: flex;
      align-items: center;
      gap: 6px;
      flex-wrap: wrap;
    }

    .btn {
      text-decoration: none;
      font-size: 0.8rem;
      font-weight: 700;
      padding: 6px 11px;
      border-radius: 4px;
      border: 1px solid var(--border-soft);
      background: var(--panel-2);
      color: var(--text);
      cursor: pointer;
      transition: 0.15s ease;
    }

    .btn:hover {
      border-color: var(--accent);
      color: var(--accent);
    }

    .btn-accent {
      background: var(--accent);
      color: #07080a;
      border-color: var(--accent);
    }

    .btn-accent:hover {
      background: var(--accent-dark);
      color: #07080a;
    }

    /* Grilla principal tipo paneles con marco blanco de tu referencia */
    main {
      flex: 1;
      display: grid;
      grid-template-columns: 1fr 350px;
      gap: 14px;
      padding: 14px;
      min-height: 0;
    }

    .panel-frame {
      background: rgba(10, 12, 16, 0.92);
      border: 2px solid var(--border);
      box-shadow: 0 0 0 2px rgba(255, 230, 0, 0.22);
      display: flex;
      flex-direction: column;
      min-height: 0;
    }

    /* Columna izquierda */
    .left-stack {
      display: flex;
      flex-direction: column;
      gap: 14px;
      min-width: 0;
    }

    .player-toolbar {
      background: var(--panel);
      border-bottom: 1px solid var(--border-soft);
      padding: 8px 12px;
      display: flex;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
    }

    .player-toolbar input {
      flex: 1;
      min-width: 210px;
      background: #07080a;
      border: 1px solid var(--border-soft);
      color: var(--text);
      padding: 7px 10px;
      border-radius: 4px;
      font-size: 0.82rem;
    }

    .player-toolbar input:focus {
      outline: none;
      border-color: var(--accent);
    }

    .player-wrapper {
      position: relative;
      width: 100%;
      flex: 1;
      min-height: 360px;
      background: #000;
    }

    .player-wrapper iframe {
      width: 100%;
      height: 100%;
      border: none;
    }

    .player-notice {
      background: var(--panel);
      border-top: 1px solid var(--border-soft);
      padding: 7px 12px;
      font-size: 0.78rem;
      color: var(--muted);
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      flex-wrap: wrap;
    }

    .player-notice strong {
      color: var(--accent);
    }

    /* Columna derecha: Chat + Sync */
    .right-stack {
      display: flex;
      flex-direction: column;
      gap: 14px;
      min-height: 0;
    }

    .sync-box {
      padding: 12px;
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .sync-box h2 {
      font-size: 0.82rem;
      text-transform: uppercase;
      letter-spacing: 0.6px;
      color: var(--accent);
    }

    .sync-box p {
      font-size: 0.78rem;
      color: var(--silver);
      line-height: 1.35;
    }

    .chat-header {
      padding: 10px 12px;
      border-bottom: 1px solid var(--border-soft);
      background: var(--panel);
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 0.84rem;
      font-weight: 700;
      text-transform: uppercase;
    }

    .chat-frame {
      flex: 1;
      width: 100%;
      min-height: 420px;
      border: none;
      background: #07080a;
    }

    .chat-footer {
      padding: 10px;
      border-top: 1px solid var(--border-soft);
      background: var(--panel);
      font-size: 0.75rem;
      color: var(--muted);
      text-align: center;
    }

    .chat-footer a {
      display: block;
      margin-top: 6px;
    }

    @media (max-width: 980px) {
      main {
        grid-template-columns: 1fr;
      }
      .player-wrapper {
        aspect-ratio: 16 / 9;
        min-height: 0;
      }
      .chat-frame {
        min-height: 380px;
      }
    }
  </style>
</head>
<body>

  <header>
    <div class="brand">
      <div class="brand-dot"></div>
      <h1>BILLYVFA</h1>
      <span>Reacciones en vivo</span>
    </div>

    <nav class="socials" aria-label="Redes sociales de BILLYVFA">
      <a class="btn btn-accent" href="https://kick.com/billyvfa" target="_blank" rel="noopener">Kick</a>
      <a class="btn" href="https://www.youtube.com/@billyvfa" target="_blank" rel="noopener">YouTube</a>
      <a class="btn" href="https://www.tiktok.com/@billyvfa" target="_blank" rel="noopener">TikTok</a>
      <a class="btn" href="https://www.instagram.com/billyvfa" target="_blank" rel="noopener">Instagram</a>
      <a class="btn" href="https://x.com/billyvfa" target="_blank" rel="noopener">X</a>
      <a class="btn" href="https://www.facebook.com/billyvfa" target="_blank" rel="noopener">Facebook</a>
    </nav>
  </header>

  <main>
    <div class="left-stack">
      <section class="panel-frame" style="flex: 1;">
        <div class="player-toolbar">
          <input
            type="text"
            id="videoUrl"
            placeholder="Pega aquí el enlace embed de tu sala o video (sin mostrar anime con copyright en Kick)"
          />
          <button class="btn btn-accent" onclick="cargarVideo()">Cargar</button>
          <button class="btn" onclick="recargarVideo()">↻ Recargar</button>
        </div>

        <div class="player-wrapper">
          <iframe
            id="reproductor"
            src="https://player.kick.com/billyvfa"
            allow="autoplay; fullscreen; picture-in-picture; encrypted-media"
            allowfullscreen
          ></iframe>
        </div>

        <div class="player-notice">
          <span>¿No ves o no oyes? Toca el reproductor o usa <strong>Recargar</strong>.</span>
          <span>Canal principal: <strong>kick.com/billyvfa</strong></span>
        </div>
      </section>
    </div>

    <aside class="right-stack">
      <section class="panel-frame sync-box">
        <h2>Guía rápida para el directo</h2>
        <p>
          Mantén tu cámara y contador de tiempo en Kick para evitar strikes, y comenta todo aquí para subir métricas.
        </p>
      </section>

      <section class="panel-frame" style="flex: 1;">
        <div class="chat-header">
          <span>Chat de BILLYVFA</span>
          <span style="color: var(--accent);">● Kick</span>
        </div>

        <iframe
          class="chat-frame"
          src="https://kick.com/popout/billyvfa/chat"
        ></iframe>

        <div class="chat-footer">
          Si el chat no permite iniciar sesión aquí, ábrelo directo en Kick:
          <a class="btn btn-accent" href="https://kick.com/popout/billyvfa/chat" target="_blank" rel="noopener">
            Abrir chat en Kick
          </a>
        </div>
      </section>
    </aside>
  </main>

  <script>
    const iframe = document.getElementById("reproductor");
    const input = document.getElementById("videoUrl");

    function cargarVideo() {
      const url = input.value.trim();
      if (!url) return;
      iframe.src = url;
    }

    function recargarVideo() {
      const actual = iframe.src;
      iframe.src = "";
      setTimeout(() => {
        iframe.src = actual;
      }, 150);
    }
  </script>

</body>

<div id="aviso-modal" style="position: fixed; inset: 0; background: rgba(0, 0, 0, 0.82); display: flex; align-items: center; justify-content: center; z-index: 9999; padding: 16px;">
  <div style="background: #0e1014; border: 2px solid #ffffff; box-shadow: 0 0 0 3px rgba(255, 230, 0, 0.3); max-width: 420px; width: 100%; padding: 20px; text-align: center;">
    <h2 style="color: #ffe600; font-size: 1.1rem; text-transform: uppercase; margin-bottom: 10px;">
      Aviso de BILLYVFA
    </h2>
    <p style="color: #f8fafc; font-size: 0.9rem; line-height: 1.45; margin-bottom: 16px;">
      Para comentar en vivo, abre el chat oficial de Kick con el botón amarillo. Aquí abajo solo se puede leer.
    </p>
    <button onclick="document.getElementById('aviso-modal').style.display='none'" style="background: #ffe600; color: #07080a; border: none; border-radius: 4px; padding: 8px 18px; font-weight: 800; cursor: pointer; text-transform: uppercase;">
      Entendido
    </button>
  </div>
</div>

</html>
