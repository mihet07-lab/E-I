<!doctype html>
<html lang="ro">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>E+I</title>
  <style>
    html, body {
      height: 100%;
      margin: 0;
      background: #ffffff;
      color: #0b0b0c;
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
    }
    .wrap {
      min-height: 100%;
      display: grid;
      place-items: center;
      padding: 28px;
      text-align: center;
      cursor: pointer;
      user-select: none;
      -webkit-tap-highlight-color: transparent;
      transition: opacity 0.25s ease;
    }
    .wrap.leaving {
      opacity: 0;
    }
    .msg {
      max-width: 520px;
      line-height: 1.55;
      font-size: 22px;
      white-space: pre-line;
    }
    .hint {
      margin-top: 38px;
      font-size: 13px;
      letter-spacing: 0.14em;
      text-transform: uppercase;
      opacity: 0.68;
    }
  </style>
</head>
<body>
  <div id="wrap" class="wrap" role="button" tabindex="0" onclick="go()" onkeydown="if(event.key==='Enter'||event.key===' ')go()">
    <div>
      <div class="msg">Îmi pare rău.
Te rog nu mă uita.</div>
      <div class="hint">APASA ORIUNDE PE ECRAN</div>
    </div>
  </div>
  <script>
    const TARGET_URL = "https://youtu.be/zFQTYwiw6As?is=w5ZT9tD_S2ybKZTS";
    let navigated = false;
    function go() {
      if (navigated) return;
      navigated = true;
      document.getElementById("wrap").classList.add("leaving");
      setTimeout(() => {
        window.location.href = TARGET_URL;
      }, 220);
    }
  </script>
</body>
</html>
