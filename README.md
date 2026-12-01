<div align="center">

<!-- ===== ГЛАВНЫЙ АНИМИРОВАННЫЙ ЗАГОЛОВОК ===== -->
<a href="https://github.com/banan2134">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=28&duration=2000&pause=700&color=FFC928&center=true&vCenter=true&width=900&height=80&lines=Hi%2C+I'm+banan2134_%3BInitializing+hardware+lab...%3BDesigning+custom+PCBs+%F0%9F%94%A7%3BSoldering+something+interesting+%E2%9A%A1%3BExploring+embedded+systems+%F0%9F%96%A5%EF%B8%8F%3BTurning+ideas+into+hardware+%F0%9F%92%A1%3BSYSTEM+STATUS%3A+ONLINE+%E2%9C%85" alt="Typing SVG" />
</a>

<!-- ===== СТАТУС-ПАНЕЛЬ ===== -->
<img src="https://img.shields.io/badge/STATUS-ONLINE-FFC928?style=for-the-badge&labelColor=1a1a1a&logo=statuspage&logoColor=FFC928" />
<img src="https://img.shields.io/badge/FOCUS-HARDWARE%20LAB-FFC928?style=for-the-badge&labelColor=1a1a1a&logo=espressif&logoColor=FFC928" />
<img src="https://img.shields.io/badge/MODE-BUILDING-FFC928?style=for-the-badge&labelColor=1a1a1a&logo=gnometerminal&logoColor=FFC928" />

<br/><br/>

<!-- ===== РАЗДЕЛИТЕЛЬ ===== -->
<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%" />

<!-- ===== ПОДЗАГОЛОВОК ===== -->
<h3>
  <code>PCB DESIGN</code> · <code>ELECTRONICS</code> · <code>HARDWARE</code> · <code>SOFTWARE</code>
</h3>

<br/>

<!-- ===== КРАСИВАЯ SVG-АНИМАЦИЯ "ПЕЧАТНАЯ ПЛАТА" ===== -->
<svg width="900" height="220" viewBox="0 0 900 220" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <!-- Градиент фона -->
    <linearGradient id="bgGrad" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#0d1117"/>
      <stop offset="50%" stop-color="#161b22"/>
      <stop offset="100%" stop-color="#0d1117"/>
    </linearGradient>

    <!-- Градиент дорожек -->
    <linearGradient id="traceGrad" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="#FFC928" stop-opacity="0.1"/>
      <stop offset="50%" stop-color="#FFC928" stop-opacity="1"/>
      <stop offset="100%" stop-color="#FFC928" stop-opacity="0.1"/>
    </linearGradient>

    <!-- Градиент свечения -->
    <radialGradient id="glowGrad" cx="50%" cy="50%" r="50%">
      <stop offset="0%" stop-color="#FFC928" stop-opacity="0.8"/>
      <stop offset="100%" stop-color="#FFC928" stop-opacity="0"/>
    </radialGradient>

    <!-- Фильтр свечения -->
    <filter id="glow" x="-50%" y="-50%" width="200%" height="200%">
      <feGaussianBlur stdDeviation="3" result="coloredBlur"/>
      <feMerge>
        <feMergeNode in="coloredBlur"/>
        <feMergeNode in="SourceGraphic"/>
      </feMerge>
    </filter>

    <!-- Фильтр сильного свечения -->
    <filter id="strongGlow" x="-50%" y="-50%" width="200%" height="200%">
      <feGaussianBlur stdDeviation="6" result="coloredBlur"/>
      <feMerge>
        <feMergeNode in="coloredBlur"/>
        <feMergeNode in="coloredBlur"/>
        <feMergeNode in="SourceGraphic"/>
      </feMerge>
    </filter>
  </defs>

  <!-- Фон -->
  <rect width="900" height="220" rx="12" fill="url(#bgGrad)" stroke="#FFC928" stroke-width="1" stroke-opacity="0.3"/>

  <!-- Сетка -->
  <g stroke="#FFC928" stroke-opacity="0.05" stroke-width="1">
    <line x1="0" y1="55" x2="900" y2="55"/>
    <line x1="0" y1="110" x2="900" y2="110"/>
    <line x1="0" y1="165" x2="900" y2="165"/>
    <line x1="225" y1="0" x2="225" y2="220"/>
    <line x1="450" y1="0" x2="450" y2="220"/>
    <line x1="675" y1="0" x2="675" y2="220"/>
  </g>

  <!-- ===== ДОРОЖКИ ПЛАТЫ ===== -->
  <g stroke="#FFC928" stroke-width="1.5" fill="none" opacity="0.6">
    <!-- Горизонтальные -->
    <path d="M 30 40 H 200 L 220 60 H 400"/>
    <path d="M 30 90 H 150 L 170 110 H 350 L 380 90 H 500"/>
    <path d="M 30 150 H 250 L 280 180 H 500"/>
    <path d="M 550 40 H 700 L 720 20 H 870"/>
    <path d="M 550 100 H 800"/>
    <path d="M 550 150 H 650 L 680 180 H 870"/>
    <!-- Вертикальные -->
    <path d="M 200 40 V 100"/>
    <path d="M 400 60 V 140"/>
    <path d="M 500 90 V 180"/>
    <path d="M 700 40 V 100"/>
    <path d="M 800 100 V 180"/>
  </g>

  <!-- ===== ПУЛЬСИРУЮЩИЕ ТОЧКИ (СИГНАЛЫ) ===== -->
  <g filter="url(#glow)">
    <circle cx="200" cy="60" r="4" fill="#FFC928">
      <animate attributeName="opacity" values="0.3;1;0.3" dur="1.5s" repeatCount="indefinite"/>
    </circle>
    <circle cx="400" cy="60" r="4" fill="#FFC928">
      <animate attributeName="opacity" values="1;0.3;1" dur="1.5s" repeatCount="indefinite"/>
    </circle>
    <circle cx="500" cy="90" r="4" fill="#FFC928">
      <animate attributeName="opacity" values="0.3;1;0.3" dur="2s" repeatCount="indefinite"/>
    </circle>
    <circle cx="700" cy="40" r="4" fill="#FFC928">
      <animate attributeName="opacity" values="1;0.3;1" dur="1.8s" repeatCount="indefinite"/>
    </circle>
    <circle cx="800" cy="100" r="4" fill="#FFC928">
      <animate attributeName="opacity" values="0.3;1;0.3" dur="1.2s" repeatCount="indefinite"/>
    </circle>
  </g>

  <!-- ===== ЧИП В ЦЕНТРЕ ===== -->
  <g transform="translate(430, 85)">
    <rect x="0" y="0" width="80" height="60" rx="4" fill="#1a1a1a" stroke="#FFC928" stroke-width="1.5"/>
    <!-- Ножки чипа -->
    <g fill="#FFC928">
      <rect x="8" y="-4" width="6" height="4"/>
      <rect x="20" y="-4" width="6" height="4"/>
      <rect x="32" y="-4" width="6" height="4"/>
      <rect x="44" y="-4" width="6" height="4"/>
      <rect x="56" y="-4" width="6" height="4"/>
      <rect x="68" y="-4" width="6" height="4"/>
      <rect x="8" y="60" width="6" height="4"/>
      <rect x="20" y="60" width="6" height="4"/>
      <rect x="32" y="60" width="6" height="4"/>
      <rect x="44" y="60" width="6" height="4"/>
      <rect x="56" y="60" width="6" height="4"/>
      <rect x="68" y="60" width="6" height="4"/>
    </g>
    <!-- Надпись на чипе -->
    <text x="40" y="30" text-anchor="middle" fill="#FFC928" font-family="Fira Code, monospace" font-size="10" font-weight="700">banan</text>
    <text x="40" y="45" text-anchor="middle" fill="#FFC928" font-family="Fira Code, monospace" font-size="8" opacity="0.7">2134</text>
    <!-- Пульсация чипа -->
    <animate attributeName="opacity" values="1;0.85;1" dur="2s" repeatCount="indefinite"/>
  </g>

  <!-- ===== СВЕТОДИОДЫ ===== -->
  <g filter="url(#strongGlow)">
    <circle cx="100" cy="200" r="5" fill="#00FF88">
      <animate attributeName="opacity" values="1;0.2;1" dur="1s" repeatCount="indefinite"/>
    </circle>
    <circle cx="130" cy="200" r="5" fill="#FFC928">
      <animate attributeName="opacity" values="0.2;1;0.2" dur="1.3s" repeatCount="indefinite"/>
    </circle>
    <circle cx="160" cy="200" r="5" fill="#FF3355">
      <animate attributeName="opacity" values="1;0.2;1" dur="0.8s" repeatCount="indefinite"/>
    </circle>
    <circle cx="190" cy="200" r="5" fill="#00FF88">
      <animate attributeName="opacity" values="0.2;1;0.2" dur="1.6s" repeatCount="indefinite"/>
    </circle>
  </g>

  <!-- ===== ТЕКСТ СТАТУСА ===== -->
  <text x="30" y="205" fill="#FFC928" font-family="Fira Code, monospace" font-size="10" opacity="0.6">
    [HW_LAB]
  </text>
  <text x="870" y="205" text-anchor="end" fill="#00FF88" font-family="Fira Code, monospace" font-size="10">
    ● ONLINE
  </text>

  <!-- ===== БЕГУЩИЙ ОГОНЕК ===== -->
  <rect x="0" y="0" width="900" height="2" fill="url(#traceGrad)">
    <animate attributeName="x" values="-900;900" dur="4s" repeatCount="indefinite"/>
  </rect>
  <rect x="0" y="218" width="900" height="2" fill="url(#traceGrad)">
    <animate attributeName="x" values="900;-900" dur="4s" repeatCount="indefinite"/>
  </rect>
</svg>

<br/><br/>

<!-- ===== ТЕХНОЛОГИЧЕСКИЙ СТЕК ===== -->
<h3>⚡ Tech Arsenal</h3>

<p>
  <img src="https://img.shields.io/badge/KiCad-FFC928?style=for-the-badge&logo=kicad&logoColor=1a1a1a" />
  <img src="https://img.shields.io/badge/Altium-FFC928?style=for-the-badge&logo=altiumdesigner&logoColor=1a1a1a" />
  <img src="https://img.shields.io/badge/C-FFC928?style=for-the-badge&logo=c&logoColor=1a1a1a" />
  <img src="https://img.shields.io/badge/C++-FFC928?style=for-the-badge&logo=cplusplus&logoColor=1a1a1a" />
  <img src="https://img.shields.io/badge/Python-FFC928?style=for-the-badge&logo=python&logoColor=1a1a1a" />
  <img src="https://img.shields.io/badge/Arduino-FFC928?style=for-the-badge&logo=arduino&logoColor=1a1a1a" />
  <img src="https://img.shields.io/badge/ESP32-FFC928?style=for-the-badge&logo=espressif&logoColor=1a1a1a" />
  <img src="https://img.shields.io/badge/STM32-FFC928?style=for-the-badge&logo=stmicroelectronics&logoColor=1a1a1a" />
</p>

<br/>

<!-- ===== СТАТИСТИКА ===== -->
<div align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=banan2134&show_icons=true&theme=dark&bg_color=0d1117&title_color=FFC928&icon_color=FFC928&text_color=c9d1d9&border_color=FFC928&border_radius=12" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=banan2134&layout=compact&theme=dark&bg_color=0d1117&title_color=FFC928&text_color=c9d1d9&border_color=FFC928&border_radius=12" />
</div>

<br/>

<!-- ===== ЗМЕЙКА ===== -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/banan2134/banan2134/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/banan2134/banan2134/output/github-contribution-grid-snake.svg" />
  <img alt="github-snake" src="https://raw.githubusercontent.com/banan2134/banan2134/output/github-contribution-grid-snake-dark.svg" width="100%" />
</picture>

<br/>

<!-- ===== ФУТЕР ===== -->
<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%" />

<p>
  <i>「 Hardware is the body, software is the soul 」</i>
</p>

<img src="https://komarev.com/ghpvc/?username=banan2134&label=PROFILE%20VISITS&color=FFC928&style=for-the-badge" />

</div>
