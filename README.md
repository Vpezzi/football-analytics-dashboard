# ⚽ Football Analytics Dashboard

> Dashboard interactivo de analítica de fútbol con estadísticas en tiempo real, predicciones con IA y tablas de posiciones para 7 ligas.

![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white)

---

## 📸 Preview

*Un dashboard de fútbol oscuro y moderno con navegación por pestañas, estadísticas por partido y predicciones de IA.*

---

## ✨ Features

- **📅 Partidos** — Resultados recientes y próximos partidos con barras de probabilidad para 7 ligas
- **🔮 Predicciones IA** — Análisis de probabilidad (local / empate / visitante) para cada partido
- **📊 Posiciones** — Tablas completas con forma reciente, goles y puntos por liga
- **⚽ Goleadores** — Ranking de máximos anotadores con barras de progreso por liga
- **📈 Estadísticas** — Gráficos comparativos con Chart.js (puntos por liga, victorias/derrotas, UCL)
- **🖱️ Modal de detalle** — Click en cualquier partido para ver estadísticas en profundidad o predicción expandida
- **🎨 Diseño** — UI oscura con tipografía Rajdhani/DM Sans, animaciones CSS y efectos de glassmorphism

---

## 🏆 Ligas incluidas

| Liga | País | Equipos |
|------|------|---------|
| UEFA Champions League | Europa | Fase de cuartos |
| Premier League | 🏴󠁧󠁢󠁥󠁮󠁧󠁿 Inglaterra | 20 equipos |
| La Liga | 🇪🇸 España | 20 equipos |
| Bundesliga | 🇩🇪 Alemania | 18 equipos |
| Serie A | 🇮🇹 Italia | 20 equipos |
| Ligue 1 | 🇫🇷 Francia | 18 equipos |
| MLS | 🇺🇸 Estados Unidos | 28 equipos |

---

## 🚀 Cómo correrlo localmente

No necesitás instalar nada. Es un archivo HTML puro.

```bash
# Opción 1: Simplemente abrí el archivo en tu navegador
open index.html

# Opción 2: Con un servidor local (recomendado)
npx serve .
# o
python -m http.server 8000
```

Luego abrí `http://localhost:8000` en tu navegador.

---

## 🗂️ Estructura del proyecto

```
football-analytics/
│
├── index.html          # Toda la aplicación (HTML + CSS + JS en un solo archivo)
└── README.md           # Este archivo
```

El proyecto está construido como **Single Page Application** en un solo archivo HTML, sin dependencias externas salvo:
- [Chart.js 4.4.1](https://www.chartjs.org/) — gráficos (cargado via CDN)
- [Google Fonts](https://fonts.google.com/) — tipografías Rajdhani y DM Sans

---

## 🛠️ Stack técnico

| Tecnología | Uso |
|------------|-----|
| HTML5 semántico | Estructura y marcado |
| CSS3 custom properties | Theming, animaciones, layout grid |
| JavaScript vanilla (ES6+) | Lógica de UI, modales, generación dinámica de contenido |
| Chart.js | Visualizaciones de datos |
| CSS Grid & Flexbox | Layout responsive |

---

## 🔮 Próximas mejoras (roadmap)

- [ ] Conectar con API real de datos deportivos (API-Football / Football-Data.org)
- [ ] Backend en Node.js para proxy de API keys
- [ ] Historial de predicciones y precisión del modelo
- [ ] Notificaciones de goles en vivo
- [ ] Modo claro / oscuro

---

## 👤 Autor

**Valentín Pezzi**  
Estudiante de Ciberseguridad · Argentina  
[GitHub](https://github.com/Vpezzi)

---

## 📄 Licencia

Este proyecto es de uso libre para fines educativos y de portafolio.
