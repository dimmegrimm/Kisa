<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Барсик</title>
  <style>
    * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
    body {
      margin: 0;
      min-height: 100dvh;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: #e6eefc;
      color: #1c283d;
      display: flex;
      justify-content: center;
    }
    .app {
      width: 100%;
      max-width: 460px;
      height: 100dvh;
      display: flex;
      flex-direction: column;
      padding: 14px 16px 16px;
      gap: 10px;
    }
    .top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      background: #fff;
      padding: 8px 14px;
      border-radius: 16px;
      font-size: 13px;
      font-weight: 600;
      box-shadow: 0 2px 8px rgba(28, 40, 61, 0.06);
    }
    .stage {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 8px;
      flex-shrink: 0;
    }
    .cat-box {
      position: relative;
      width: 190px;
      height: 180px;
      cursor: pointer;
      user-select: none;
    }
    .cat-box:active { transform: scale(0.96); }
    .cat-box.pet #body { animation: bounce 0.35s ease 2; }
    .cat-box.pet #tail { animation: wag 0.25s ease 4; }
    #tail { transform-origin: 150px 156px; }
    @keyframes bounce {
      0%, 100% { transform: translateY(0); }
      50% { transform: translateY(-5px); }
    }
    @keyframes wag {
      0%, 100% { transform: rotate(0deg); }
      50% { transform: rotate(16deg); }
    }
    .fx {
      position: absolute;
      top: 24px;
      left: 50%;
      transform: translateX(-50%);
      font-size: 24px;
      pointer-events: none;
      animation: popUp 0.85s ease-out forwards;
    }
    @keyframes popUp {
      0% { opacity: 1; transform: translate(-50%, 0) scale(0.8); }
      100% { opacity: 0; transform: translate(-50%, -52px) scale(1.25); }
    }
    .row {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
      justify-content: center;
    }
    .emo {
      width: 44px;
      height: 44px;
      border: 2px solid transparent;
      border-radius: 50%;
      background: #fff;
      font-size: 21px;
      cursor: pointer;
      box-shadow: 0 2px 8px rgba(28, 40, 61, 0.08);
    }
    .emo.active { border-color: #356fd6; background: #eef4ff; }
    .chip {
      border: 1px solid #c6d4ee;
      background: #fff;
      color: #1c283d;
      border-radius: 999px;
      padding: 6px 12px;
      font-size: 12px;
      font-weight: 600;
      cursor: pointer;
    }
    .chat {
      flex: 1;
      min-height: 0;
      overflow-y: auto;
      display: flex;
      flex-direction: column;
      gap: 8px;
      padding: 4px 2px;
    }
    .msg {
      max-width: 85%;
      padding: 10px 14px;
      border-radius: 16px;
      font-size: 15px;
      line-height: 1.38;
      box-shadow: 0 2px 6px rgba(28, 40, 61, 0.05);
    }
    .msg.cat { align-self: flex-start; background: #fff; border-bottom-left-radius: 5px; }
    .msg.me { align-self: flex-end; background: #d6e4ff; border-bottom-right-radius: 5px; }
    .form {
      display: flex;
      gap: 8px;
      flex-shrink: 0;
    }
    .input {
      flex: 1;
      height: 46px;
      border: 1.5px solid #c6d4ee;
      border-radius: 999px;
      padding: 0 16px;
      font-size: 15px;
      background: #fff;
      outline: none;
    }
    .input:focus { border-color: #356fd6; }
    .btn {
      height: 46px;
      padding: 0 20px;
      border: none;
      border-radius: 999px;
      background: #356fd6;
      color: #fff;
      font-size: 15px;
      font-weight: 700;
      cursor: pointer;
    }
  </style>
</head>
<body>
  <div class="app">
    <div class="top">
      <span>🐾 <b id="pets">0</b> · 🐟 <b id="food">80</b>%</span>
      <span id="moodText">😊 Довольный</span>
    </div>

    <div class="stage">
      <div class="cat-box" id="catBox">
        <svg viewBox="0 0 220 200" width="100%" height="100%">
          <path id="tail" d="M148 156 C184 156, 198 130, 186 106" fill="none" stroke="#f79f40" stroke-width="14" stroke-linecap="round" />
          <g id="body">
            <ellipse cx="105" cy="148" rx="44" ry="38" fill="#f79f40" />
            <ellipse cx="105" cy="154" rx="26" ry="24" fill="#ffe1c2" />
            <ellipse cx="82" cy="180" rx="16" ry="10" fill="#ffe1c2" />
            <ellipse cx="128" cy="180" rx="16" ry="10" fill="#ffe1c2" />
            <polygon points="56,74 64,26 98,54" fill="#f79f40" />
            <polygon points="64,66 69,38 89,54" fill="#f8a7b8" />
            <polygon points="154,74 146,26 112,54" fill="#f79f40" />
            <polygon points="146,66 141,38 121,54" fill="#f8a7b8" />
            <ellipse cx="105" cy="84" rx="54" ry="44" fill="#f79f40" />
            <g stroke="#3d281c" stroke-width="2.6" stroke-linecap="round">
              <line x1="28" y1="86" x2="62" y2="90" />
              <line x1="26" y1="98" x2="62" y2="96" />
              <line x1="182" y1="86" x2="148" y2="90" />
              <line x1="184" y1="98" x2="148" y2="96" />
            </g>
            <g id="eyesOpen">
              <ellipse cx="82" cy="78" rx="8" ry="11" fill="#2d1c12" />
              <circle cx="80" cy="74" r="3" fill="#fff" />
              <ellipse cx="128" cy="78" rx="8" ry="11" fill="#2d1c12" />
              <circle cx="126" cy="74" r="3" fill="#fff" />
            </g>
            <g id="eyesHappy" stroke="#2d1c12" stroke-width="4" fill="none" stroke-linecap="round" opacity="0">
              <path d="M72 80 Q82 68 92 80" />
              <path d="M118 80 Q128 68 138 80" />
            </g>
            <g id="brows" stroke="#3d281c" stroke-width="3" stroke-linecap="round" opacity="0">
              <line id="bL" x1="72" y1="64" x2="90" y2="70" />
              <line id="bR" x1="138" y1="64" x2="120" y2="70" />
            </g>
            <polygon points="100,90 110,90 105,96" fill="#f79eb1" />
            <path id="mNormal" d="M91 98 Q98 106 105 97 Q112 106 119 98" fill="none" stroke="#2d1c12" stroke-width="3" stroke-linecap="round" />
            <circle id="mWow" cx="105" cy="102" r="5" fill="#2d1c12" opacity="0" />
            <path id="mSad" d="M95 104 Q105 96 115 104" fill="none" stroke="#2d1c12" stroke-width="3" stroke-linecap="round" opacity="0" />
          </g>
        </svg>
      </div>

      <div class="row">
        <button class="emo active" data-mood="happy" type="button">😊</button>
        <button class="emo" data-mood="sad" type="button">😢</button>
        <button class="emo" data-mood="angry" type="button">😠</button>
        <button class="emo" data-mood="wow" type="button">😮</button>
        <button class="emo" id="feedBtn" type="button">🐟</button>
      </div>

      <div class="row">
        <button class="chip" type="button" data-ask="Как настроение?">Настроение</button>
        <button class="chip" type="button" data-ask="Какая погода?">Погода</button>
        <button class="chip" type="button" data-ask="Расскажи глупый факт">Факт</button>
      </div>
    </div>

    <div class="chat" id="chat"></div>

    <form class="form" id="form">
      <input class="input" id="input" placeholder="Напиши котику" autocomplete="off" />
      <button class="btn" type="submit">Мяу</button>
    </form>
  </div>

  <script>
    const facts = [
      "У осьминога три сердца, и когда он плывёт, одно берёт выходной.",
      "Выдры держатся за лапки во сне, чтобы не уплыть друг от друга.",
      "Кошки не чувствуют сладкое — так что я смотрю на торт чисто из любопытства.",
      "Улитка может проспать до трёх лет. Почти как я после обеда.",
      "Пингвины дарят паре красивый камешек. Я бы принёс крышечку от сметаны.",
      "Банан — ягода, а клубника нет. Мяу, живи с этим."
    ];
    const weather = [
      "По усам: если на подоконнике тепло — погода отличная!",
      "На улице как повезёт, а дома стабильно уютно.",
      "Прогноз: 100% шансов, что плед сегодня решает."
    ];
    const moods = {
      happy: ["😊 Довольный", "Мур! Настроение — солнышко."],
      sad: ["😢 Грустный", "Мяу... лапки опустились."],
      angry: ["😠 Вредный", "Фрр! Без рыбки не договариваемся."],
      wow: ["😮 Удивлённый", "МЯУ?! Вот это поворот!"]
    };

    const state = { pets: 0, food: 80, mood: "happy" };
    const chat = document.getElementById("chat");
    const catBox = document.getElementById("catBox");
    const petsEl = document.getElementById("pets");
    const foodEl = document.getElementById("food");
    const moodText = document.getElementById("moodText");
    const form = document.getElementById("form");
    const input = document.getElementById("input");
    const bL = document.getElementById("bL");
    const bR = document.getElementById("bR");
    const brows = document.getElementById("brows");

    const pick = (a) => a[Math.floor(Math.random() * a.length)];

    function addMsg(who, text) {
      const d = document.createElement("div");
      d.className = `msg ${who}`;
      d.textContent = text;
      chat.appendChild(d);
      chat.scrollTop = chat.scrollHeight;
    }

    function fx(symbol) {
      const el = document.createElement("div");
      el.className = "fx";
      el.textContent = symbol;
      catBox.appendChild(el);
      setTimeout(() => el.remove(), 850);
    }

    function setMood(m) {
      if (!moods[m]) m = "happy";
      state.mood = m;
      moodText.textContent = moods[m][0];
      document.querySelectorAll(".emo[data-mood]").forEach(b => b.classList.toggle("active", b.dataset.mood === m));
      document.getElementById("eyesHappy").setAttribute("opacity", m === "happy" ? "1" : "0");
      document.getElementById("eyesOpen").setAttribute("opacity", m === "happy" ? "0" : "1");
      document.getElementById("mNormal").setAttribute("opacity", m === "happy" ? "1" : "0");
      document.getElementById("mWow").setAttribute("opacity", m === "wow" ? "1" : "0");
      document.getElementById("mSad").setAttribute("opacity", (m === "sad" || m === "angry") ? "1" : "0");
      if (m === "angry") {
        brows.setAttribute("opacity", "1");
        bL.setAttribute("y1", "62"); bL.setAttribute("y2", "70");
        bR.setAttribute("y1", "62"); bR.setAttribute("y2", "70");
      } else if (m === "sad") {
        brows.setAttribute("opacity", "1");
        bL.setAttribute("y1", "70"); bL.setAttribute("y2", "63");
        bR.setAttribute("y1", "70"); bR.setAttribute("y2", "63");
      } else {
        brows.setAttribute("opacity", "0");
      }
    }

    function syncStats() {
      petsEl.textContent = state.pets;
      foodEl.textContent = state.food;
    }

    function reply(text) {
      const t = text.toLowerCase();
      state.food = Math.max(0, state.food - 2);
      syncStats();
      if (/погод|дожд|снег|солнц|тепл|холод/.test(t)) return pick(weather);
      if (/факт|смешн|глуп|шутк/.test(t)) { setMood("wow"); return pick(facts); }
      if (/настро|как дела|как ты/.test(t)) return moods[state.mood][1];
      if (/рыб|ед|корм|есть/.test(t)) { setMood("wow"); return "Жми на 🐟, не тяни!"; }
      if (/привет|ку|хай/.test(t)) { setMood("happy"); return "Мяу! Привет, я Барсик."; }
      if (state.food === 0) { setMood("angry"); return "Живот пустой! Дай 🐟."; }
      return pick(["Мрр, понятно!", "Мяу-мяу, расскажи ещё.", "Ага, уши навострил."]);
    }

    function send(text) {
      const v = text.trim();
      if (!v) return;
      addMsg("me", v);
      setTimeout(() => addMsg("cat", reply(v)), 220);
    }

    catBox.addEventListener("click", () => {
      state.pets += 1;
      syncStats();
      setMood("happy");
      catBox.classList.remove("pet");
      void catBox.offsetWidth;
      catBox.classList.add("pet");
      fx("💛");
      if (state.pets % 3 === 0) addMsg("cat", "Мур-мур, прямо за ушком!");
    });

    document.querySelectorAll(".emo[data-mood]").forEach(btn => {
      btn.addEventListener("click", () => {
        setMood(btn.dataset.mood);
        addMsg("cat", moods[btn.dataset.mood][1]);
      });
    });

    document.getElementById("feedBtn").addEventListener("click", () => {
      state.food = Math.min(100, state.food + 25);
      syncStats();
      setMood("happy");
      fx("🐟");
      addMsg("cat", "Ням! Рыбка зачёт.");
    });

    document.querySelectorAll(".chip").forEach(c => c.addEventListener("click", () => send(c.dataset.ask)));
    form.addEventListener("submit", (e) => { e.preventDefault(); send(input.value); input.value = ""; });

    setMood("happy");
    syncStats();
    addMsg("cat", "Мяу! Я Барсик. Напиши мне или погладь.");
  </script>
</body>
</html>
