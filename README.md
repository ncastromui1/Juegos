# Tres en Raya 🎮

Juego interactivo de Tres en Raya (Tic Tac Toe) implementado con **HTML5**, **CSS3** y **JavaScript vanilla** (ES6+). Juega contra una IA con estrategia defensiva.

## 📋 Tabla de Contenidos

- [Características](#características)
- [Requisitos](#requisitos)
- [Instalación](#instalación)
- [Cómo Jugar](#cómo-jugar)
- [Arquitectura](#arquitectura)
- [Estructura del Proyecto](#estructura-del-proyecto)
- [Testing](#testing)
- [Roadmap](#roadmap)
- [Licencia](#licencia)

---

## ✨ Características

### Funcionalidad
- ✅ Tablero 3x3 interactivo
- ✅ Usuario juega como **X** (siempre primero)
- ✅ IA juega como **O** (respuesta automática)
- ✅ Detección automática de ganador
- ✅ Detección de empate
- ✅ Botón "Nueva Partida" para reiniciar

### Experiencia de Usuario
- 📱 Diseño **responsive** (mobile, tablet, desktop)
- ♿ **Accesible** (WCAG AA, aria-labels, semantic HTML)
- 🎨 Interfaz moderna con animaciones
- 🌙 Soporte para modo oscuro (prefers-color-scheme)
- ⌨️ Navegación por teclado

### Tecnología
- 🏗️ Arquitectura modular (IIFE modules, zero globals)
- 🧪 130+ tests con **Jasmine 4.5+**
- 🚀 Sin dependencias externas
- 📦 Código limpio y mantenible

---

## 🎯 Estrategia de IA

La máquina utiliza un sistema de **prioridades defensiva**:

1. **Ganar** - Si puede ganar en el siguiente movimiento, lo hace
2. **Bloquear** - Si el jugador puede ganar, lo bloquea
3. **Estrategia** - Si nada urgente: Esquinas > Centro > Bordes

**Resultado**: IA nunca pierde (máximo empate con juego perfecto)

---

## 🚀 Instalación

### Requisitos Previos
- Navegador web moderno (Chrome, Firefox, Safari, Edge)
- Sin instalación de dependencias requerida

### Pasos

1. **Clonar o descargar el proyecto**
   ```bash
   git clone https://github.com/usuario/TresEnRaya.git
   cd TresEnRaya
   ```

2. **Abrir en navegador**
   - Doble clic en `index.html`
   - O arrastra `index.html` a tu navegador
   - O sirve con un servidor local (recomendado para testing)

3. **Servidor Local** (para desarrollo)
   ```bash
   # Con Python 3
   python -m http.server 8000
   
   # Con Node.js (http-server)
   npx http-server
   
   # Con Live Server en VS Code
   # Extensión: "Live Server" → Click derecho → Open with Live Server
   ```

   Luego abre: `http://localhost:8000`

---

## 🎮 Cómo Jugar

### Reglas
1. **Tú eres X** (juega primero)
2. **La máquina es O** (responde automáticamente después)
3. **Objetivo**: Consigue 3 símbolos seguidos (horizontal, vertical o diagonal)
4. Primero en hacerlo **gana**
5. Si se llenan las 9 celdas sin ganador = **empate**

### Jugabilidad
1. Haz clic en una celda vacía para colocar tu **X**
2. La pantalla mostrará: **"Turno máquina"**
3. Espera 0.5-1 segundo (IA piensa)
4. La **O** de la máquina aparecerá automáticamente
5. Alternad hasta terminar

### Resultados
- **¡Ganaste! 🎉** - Consigues 3 X seguidas (línea resaltada)
- **La máquina ganó 🤖** - Si O consigue 3 seguidas
- **¡Empate! 🤝** - Se llenan 9 celdas sin ganador

### Nueva Partida
- Haz clic en **"Nueva Partida"** (después de terminar)
- El tablero se limpia
- Vuelves a ser X

---

## 🏗️ Arquitectura

### Patrón de Diseño: Service-Based Architecture

```
┌─────────────────────────────────────┐
│           index.html                │ ← Punto de entrada
└─────────────────────────────────────┘
              │
              ├─→ styles.css (UI)
              │
              └─→ src/
                  ├─ app.js (Bootstrap)
                  │
                  ├─ orchestrator.js (Game Loop Coordinator)
                  │
                  ├─ game-engine/ (Pure Business Logic)
                  │  ├─ board.js (State Management)
                  │  ├─ rules.js (Win/Draw Detection)
                  │  └─ ai.js (Strategy Engine)
                  │
                  └─ ui/ (DOM Manipulation)
                     ├─ renderer.js (Rendering)
                     └─ event-handler.js (Input Capture)
```

### Módulos

| Módulo | Responsabilidad | Tipo |
|--------|-----------------|------|
| `board.js` | Estado del tablero, validación de movimientos | Game Engine |
| `rules.js` | Detección de ganador, empate, líneas ganadoras | Game Engine |
| `ai.js` | Estrategia IA (win/block/strategic) | Game Engine |
| `renderer.js` | Actualizar DOM basado en state | UI |
| `event-handler.js` | Capturar clicks, prevenir race conditions | UI |
| `orchestrator.js` | Coordinar flujo del juego (mediator) | Coordinator |
| `app.js` | Bootstrap, inicializar listeners | Entry Point |

### Principios Arquitectónicos

- **Separación de Concerns**: Game logic ≠ UI manipulation
- **Pure Functions**: game-engine sin dependencias del DOM
- **Immutability**: Board state retorna copias, no referencias
- **IIFE Modules**: Zero global variables
- **Thin Mediator**: Orchestrator solo coordina

---

## 📁 Estructura del Proyecto

```
TresEnRaya/
├── index.html              # Punto de entrada HTML
├── styles.css              # Estilos CSS (responsive, dark mode)
├── README.md               # Este archivo
├── READMEkid.md            # README para niños
│
├── src/                    # Código fuente
│   ├── app.js
│   ├── orchestrator.js
│   ├── game-engine/
│   │   ├── board.js
│   │   ├── rules.js
│   │   └── ai.js
│   └── ui/
│       ├── renderer.js
│       └── event-handler.js
│
├── tests/                  # Suite de tests Jasmine
│   ├── runner.html         # Test runner
│   ├── board.test.js       # 40+ specs
│   ├── rules.test.js       # 40+ specs
│   ├── ai.test.js          # 28 specs
│   └── orchestrator.test.js # 25 specs
│
└── 01-docs/                # Documentación y especificaciones
    ├── 00-auxiliares/      # Proceso de desarrollo
    └── 01-iniciales/       # Requisitos iniciales
```

---

## 🧪 Testing

### Ejecutar Tests

1. **Abre el test runner**
   ```
   tests/runner.html
   ```
   Doble clic o arrastra a navegador

2. **Ver resultados**
   - Verde = spec pasó ✅
   - Rojo = spec falló ❌
   - Total: 130+ tests

### Cobertura

| Test Suite | Specs | Cobertura |
|-----------|-------|-----------|
| board.test.js | 40+ | Inicialización, validación, movimientos, edge cases |
| rules.test.js | 40+ | 8 líneas ganadoras, empate, casos especiales |
| ai.test.js | 28 | Estrategia win/block, performance, edge cases |
| orchestrator.test.js | 25 | Game flow, turn alternation, state integrity |

### Escribir Nuevos Tests

```javascript
describe("Mi Feature", () => {
  beforeEach(() => {
    // Setup antes de cada test
    BoardModule.initializeBoard();
  });

  it("Debe hacer algo", () => {
    // Arrange
    const board = BoardModule.getBoard();
    
    // Act
    BoardModule.placeSymbol(0, "X");
    
    // Assert
    expect(board[0]).toBe("X");
  });
});
```

---

## 📊 Estadísticas del Código

- **HTML**: 50 líneas (semántico)
- **CSS**: 300+ líneas (responsive, dark mode)
- **JavaScript**: 750+ líneas (7 módulos)
- **Tests**: 1000+ líneas (130+ specs)
- **Total**: 2000+ líneas de código

---

## 🔧 Roadmap

### v1.0 ✅ (COMPLETADO)
- [x] Tablero 3x3 funcional
- [x] IA defensiva
- [x] Detección de ganador/empate
- [x] 130+ tests
- [x] Accesibilidad WCAG AA
- [x] Responsive design

### v2.0 🔜 (FUTURO - IDEAS)
- [ ] Niveles de dificultad (fácil, normal, difícil)
- [ ] Estadísticas (victorias, derrotas, empates)
- [ ] Rankings / High scores
- [ ] Modo 2 jugadores (PvP)
- [ ] Temas adicionales (colores personalizados)
- [ ] Sonidos / Efectos
- [ ] Modo offline / PWA
- [ ] Internacionalización (múltiples idiomas)

---

## 🤝 Contribuir

Las contribuciones son bienvenidas:

1. Fork el proyecto
2. Crea un branch (`git checkout -b feature/MiFeature`)
3. Commit cambios (`git commit -m 'Agrego MiFeature'`)
4. Push a branch (`git push origin feature/MiFeature`)
5. Abre Pull Request

---

## 📝 Licencia

Este proyecto está bajo licencia **MIT**. Eres libre de:
- Usar
- Modificar
- Distribuir

Con mención de créditos.

---

## 👨‍💻 Autor

Desarrollado con metodología **Devloop 2.0** (SPECIFY → GENERATE → TEST → REFINE)

---

## 📞 Soporte

¿Encontraste un bug? ¿Tienes una sugerencia?

- 🐛 [Reportar bug](https://github.com/usuario/TresEnRaya/issues)
- 💡 [Sugerir mejora](https://github.com/usuario/TresEnRaya/discussions)

---

**Happy Playing! 🎮**
