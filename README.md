DOCTYPE html>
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
      
      
      