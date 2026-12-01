
---

## 🎨 `assets/pcb-hero.svg` (обязательно создай!)

Положи в `assets/pcb-hero.svg` в корне репозитория **`banan2134-panic`**, ветка `main`:

```xml
<svg width="900" height="220" viewBox="0 0 900 220" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <linearGradient id="bgGrad" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#0d1117"/>
      <stop offset="50%" stop-color="#161b22"/>
      <stop offset="100%" stop-color="#0d1117"/>
    </linearGradient>
    <linearGradient id="traceGrad" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="#FFC928" stop-opacity="0.1"/>
      <stop offset="50%" stop-color="#FFC928" stop-opacity="1"/>
      <stop offset="100%" stop-color="#FFC928" stop-opacity="0.1"/>
    </linearGradient>
    <filter id="glow" x="-50%" y="-50%" width="200%" height="200%">
      <feGaussianBlur stdDeviation="3" result="coloredBlur"/>
      <feMerge><feMergeNode in="coloredBlur"/><feMergeNode in="SourceGraphic"/></feMerge>
    </filter>
    <filter id="strongGlow" x="-50%" y="-50%" width="200%" height="200%">
      <feGaussianBlur stdDeviation="6" result="coloredBlur"/>
      <feMerge><feMergeNode in="coloredBlur"/><feMergeNode in="coloredBlur"/><feMergeNode in="SourceGraphic"/></feMerge>
    </filter>
  </defs>

  <rect width="900" height="220" rx="12" fill="url(#bgGrad)" stroke="#FFC928" stroke-width="1" stroke-opacity="0.3"/>

  <g stroke="#FFC928" stroke-opacity="0.05" stroke-width="1">
    <line x1="0" y1="55" x2="900" y2="55"/>
    <line x1="0" y1="110" x2="900" y2="110"/>
    <line x1="0" y1="165" x2="900" y2="165"/>
    <line x1="225" y1="0" x2="225" y2="220"/>
    <line x1="450" y1="0" x2="450" y2="220"/>
    <line x1="675" y1="0" x2="675" y2="220"/>
  </g>

  <g stroke="#FFC928" stroke-width="1.5" fill="none" opacity="0.6">
    <path d="M 30 40 H 200 L 220 60 H 400"/>
    <path d="M 30 90 H 150 L 170 110 H 350 L 380 90 H 500"/>
    <path d="M 30 150 H 250 L 280 180 H 500"/>
    <path d="M 550 40 H 700 L 720 20 H 870"/>
    <path d="M 550 100 H 800"/>
    <path d="M 550 150 H 650 L 680 180 H 870"/>
    <path d="M 200 40 V 100"/>
    <path d="M 400 60 V 140"/>
    <path d="M 500 90 V 180"/>
    <path d="M 700 40 V 100"/>
    <path d="M 800 100 V 180"/>
  </g>

  <g filter="url(#glow)">
    <circle cx="200" cy="60" r="4" fill="#FFC928"><animate attributeName="opacity" values="0.3;1;0.3" dur="1.5s" repeatCount="indefinite"/></circle>
    <circle cx="400" cy="60" r="4" fill="#FFC928"><animate attributeName="opacity" values="1;0.3;1" dur="1.5s" repeatCount="indefinite"/></circle>
    <circle cx="500" cy="90" r="4" fill="#FFC928"><animate attributeName="opacity" values="0.3;1;0.3" dur="2s" repeatCount="indefinite"/></circle>
    <circle cx="700" cy="40" r="4" fill="#FFC928"><animate attributeName="opacity" values="1;0.3;1" dur="1.8s" repeatCount="indefinite"/></circle>
    <circle cx="800" cy="100" r="4" fill="#FFC928"><animate attributeName="opacity" values="0.3;1;0.3" dur="1.2s" repeatCount="indefinite"/></circle>
  </g>

  <g transform="translate(430, 85)">
    <rect x="0" y="0" width="80" height="60" rx="4" fill="#1a1a1a" stroke="#FFC928" stroke-width="1.5"/>
    <g fill="#FFC928">
      <rect x="8" y="-4" width="6" height="4"/><rect x="20" y="-4" width="6" height="4"/>
      <rect x="32" y="-4" width="6" height="4"/><rect x="44" y="-4" width="6" height="4"/>
      <rect x="56" y="-4" width="6" height="4"/><rect x="68" y="-4" width="6" height="4"/>
      <rect x="8" y="60" width="6" height="4"/><rect x="20" y="60" width="6" height="4"/>
      <rect x="32" y="60" width="6" height="4"/><rect x="44" y="60" width="6" height="4"/>
      <rect x="56" y="60" width="6" height="4"/><rect x="68" y="60" width="6" height="4"/>
    </g>
    <text x="40" y="30" text-anchor="middle" fill="#FFC928" font-family="Fira Code, monospace" font-size="10" font-weight="700">banan</text>
    <text x="40" y="45" text-anchor="middle" fill="#FFC928" font-family="Fira Code, monospace" font-size="8" opacity="0.7">2134</text>
  </g>

  <g filter="url(#strongGlow)">
    <circle cx="100" cy="200" r="5" fill="#00FF88"><animate attributeName="opacity" values="1;0.2;1" dur="1s" repeatCount="indefinite"/></circle>
    <circle cx="130" cy="200" r="5" fill="#FFC928"><animate attributeName="opacity" values="0.2;1;0.2" dur="1.3s" repeatCount="indefinite"/></circle>
    <circle cx="160" cy="200" r="5" fill="#FF3355"><animate attributeName="opacity" values="1;0.2;1" dur="0.8s" repeatCount="indefinite"/></circle>
    <circle cx="190" cy="200" r="5" fill="#00FF88"><animate attributeName="opacity" values="0.2;1;0.2" dur="1.6s" repeatCount="indefinite"/></circle>
  </g>

  <text x="30" y="205" fill="#FFC928" font-family="Fira Code, monospace" font-size="10" opacity="0.6">[HW_LAB]</text>
  <text x="870" y="205" text-anchor="end" fill="#00FF88" font-family="Fira Code, monospace" font-size="10">● ONLINE</text>

  <rect x="0" y="0" width="900" height="2" fill="url(#traceGrad)"><animate attributeName="x" values="-900;900" dur="4s" repeatCount="indefinite"/></rect>
  <rect x="0" y="218" width="900" height="2" fill="url(#traceGrad)"><animate attributeName="x" values="900;-900" dur="4s" repeatCount="indefinite"/></rect>
</svg>
