# 💻 Tres en Raya - Guía de Tecnología

Una introducción a la **tecnología web** explicada de forma simple. Aprende cómo funcionan **HTML, CSS y JavaScript** en este proyecto.

---

## 📚 Tabla de Contenidos

- [¿Qué es HTML?](#qué-es-html)
- [¿Qué es CSS?](#qué-es-css)
- [¿Qué es JavaScript?](#qué-es-javascript)
- [Estructura del Proyecto](#estructura-del-proyecto)
- [Descripción de Archivos](#descripción-de-archivos)
- [Cómo Funciona Todo Junto](#cómo-funciona-todo-junto)
- [Conceptos Clave](#conceptos-clave)
- [Preguntas Frecuentes](#preguntas-frecuentes)

---

## 🏗️ ¿Qué es HTML?

**HTML** = HyperText Markup Language (Lenguaje de Marcado de Hipertexto)

### ¿Para qué sirve?
HTML **crea la estructura** de una página web. Es como los **planos de una casa**:
- Define qué elementos existen
- Organiza el contenido
- Crea botones, títulos, cajas, etc.

### Ejemplo Simple
```html
<button>Hacer clic aquí</button>
<div>Este es un contenedor</div>
<p>Este es un párrafo</p>
```

### En Nuestro Proyecto
HTML definen:
- El **tablero** (9 botones en una cuadrícula)
- El **indicador de turno** (dónde dice "Tu turno")
- El **botón Nueva Partida**
- La estructura completa de la página

### Archivo en el Proyecto
📄 **`index.html`** - Contiene toda la estructura

---

## 🎨 ¿Qué es CSS?

**CSS** = Cascading Style Sheets (Hojas de Estilo en Cascada)

### ¿Para qué sirve?
CSS **hace que se vea bonito**. Si HTML es la estructura, CSS es la **decoración**:
- Colores
- Tamaños
- Bordes
- Espacios
- Animaciones
- Efectos visuales

### Ejemplo Simple
```css
button {
  background-color: blue;  /* Fondo azul */
  color: white;            /* Texto blanco */
  padding: 10px;           /* Espacio interno */
  border-radius: 5px;      /* Bordes redondeados */
}
```

### En Nuestro Proyecto
CSS define:
- El **tamaño del tablero**
- Los **colores** (X en azul, O en rojo)
- El **layout responsive** (se adapta a móvil, tablet, desktop)
- Las **animaciones** (línea ganadora resaltada)
- El **modo oscuro**

### Archivo en el Proyecto
🎨 **`styles.css`** - Contiene todo el diseño visual

---

## ⚙️ ¿Qué es JavaScript?

**JavaScript** = Lenguaje de Programación para el Navegador

### ¿Para qué sirve?
JavaScript **hace que funcione**. Son las **acciones interactivas**:
- Responde a clics
- Ejecuta la lógica del juego
- Actualiza la pantalla
- Almacena información

### Ejemplo Simple
```javascript
button.addEventListener('click', () => {
  console.log("¡El usuario hizo clic!");
});
```

### En Nuestro Proyecto
JavaScript:
- Detecta **clics en las celdas**
- Calcula **si alguien ganó**
- **Controla la IA** (máquina inteligente)
- **Actualiza el tablero** en pantalla
- Completa toda la **lógica del juego**

### Archivos en el Proyecto
7 archivos JavaScript (módulos):
- `board.js` - Maneja el estado del tablero
- `rules.js` - Detecta ganador/empate
- `ai.js` - La estrategia de la máquina
- `renderer.js` - Actualiza lo que ves en pantalla
- `event-handler.js` - Recibe clics del usuario
- `orchestrator.js` - Coordina todo
- `app.js` - Punto de inicio

---

## 📁 Estructura del Proyecto

```
TresEnRaya/
│
├─ index.html          ← ENTRADA: Abre este archivo
├─ styles.css          ← DISEÑO: Cómo se ve
│
├─ src/                ← CÓDIGO JAVASCRIPT
│  │
│  ├─ app.js           ← Inicio de la aplicación
│  ├─ orchestrator.js  ← "Jefe" que coordina
│  │
│  ├─ game-engine/     ← Lógica del juego (sin ver pantalla)
│  │  ├─ board.js      ← El tablero y sus datos
│  │  ├─ rules.js      ← Reglas (ganar, empate)
│  │  └─ ai.js         ← Cerebro de la máquina
│  │
│  └─ ui/              ← Interacción con el usuario
│     ├─ renderer.js   ← Dibuja en pantalla
│     └─ event-handler.js ← Captura clics
│
├─ tests/              ← PRUEBAS
│  ├─ runner.html      ← Ejecuta todos los tests
│  ├─ board.test.js    ← Pruebas del tablero
│  ├─ rules.test.js    ← Pruebas de reglas
│  ├─ ai.test.js       ← Pruebas de IA
│  └─ orchestrator.test.js ← Pruebas del juego
│
└─ 01-docs/            ← DOCUMENTACIÓN
```

---

## 📄 Descripción de Archivos

### **`index.html`** 🏠
**¿Qué es?** La estructura base de la página

**¿Qué contiene?**
- 9 botones para las celdas del tablero
- Un div para mostrar "Tu turno"
- Un botón "Nueva Partida"
- Referencias a los estilos (`styles.css`)
- Referencias al código JavaScript

**¿Por qué es importante?**
Si no existe HTML, no hay nada que ver en la pantalla.

---

### **`styles.css`** 🎨
**¿Qué es?** El "maquillaje" del juego

**¿Qué contiene?**
- Colores
- Tamaños (`44px` móvil, `60px` tablet, `90px` desktop)
- Bordes y sombras
- Animaciones (línea ganadora resaltada)
- Media queries para responsive design
- Soporte para modo oscuro

**¿Por qué es importante?**
Si no existe CSS, todo se vería feo y aburrido en gris.

---

### **`src/app.js`** 🚀
**¿Qué es?** El "botón de inicio" de la aplicación

**¿Qué hace?**
1. Espera a que cargue todo (DOMContentLoaded)
2. Conecta los event listeners
3. Inicia el primer juego
4. Captura errores

**Analogía:** Es como el encendido de un auto.

---

### **`src/orchestrator.js`** 👨‍🎤
**¿Qué es?** El "director de orquesta"

**¿Qué hace?**
- Coordina el flujo del juego
- Ejecuta `handlePlayerMove()` (tu turno)
- Ejecuta `handleMachineMove()` (turno máquina)
- Verifica si alguien ganó
- Controla el estado del juego

**Analogía:** Es como un director de cine que dice "¡Acción!" y "¡Corte!"

---

### **`src/game-engine/board.js`** 📊
**¿Qué es?** El "estado del tablero"

**¿Qué guarda?**
```javascript
const board = [
  'X', 'O', null,      // Fila 0
  'X', 'O', null,      // Fila 1
  null, null, null     // Fila 2
];
```

**¿Qué métodos tiene?**
- `initializeBoard()` - Crea un tablero nuevo
- `placeSymbol(celda, símbolo)` - Pone X u O
- `isValidMove(celda)` - ¿Es legal este movimiento?
- `getAllEmptyCells()` - ¿Qué celdas están vacias?
- `getBoard()` - Retorna el estado actual
- `resetBoard()` - Limpia todo

**Analogía:** Es como el DATOS guardados en la memoria del juego.

---

### **`src/game-engine/rules.js`** 📏
**¿Qué es?** Las "reglas del juego"

**¿Qué contiene?**
```javascript
const WINNING_LINES = [
  [0, 1, 2],  // Fila 0
  [3, 4, 5],  // Fila 1
  [6, 7, 8],  // Fila 2
  [0, 3, 6],  // Columna 0
  [1, 4, 7],  // Columna 1
  [2, 5, 8],  // Columna 2
  [0, 4, 8],  // Diagonal
  [2, 4, 6]   // Anti-diagonal
];
```

**¿Qué métodos tiene?**
- `checkWinner(board)` - ¿Quién ganó?
- `getWinningLine(board)` - ¿Cuál es la línea ganadora?
- `checkDraw(board)` - ¿Es empate?
- `checkLineComplete(board, celda, símbolo)` - ¿Esta celda completa una línea?

**Analogía:** El árbitro que decide si ganaste o no.

---

### **`src/game-engine/ai.js`** 🤖
**¿Qué es?** El "cerebro de la máquina"

**Estrategia:**
```
1. ¿Puedo ganar? → Gana
2. ¿Puede ganar el jugador? → Bloquea
3. Si nada urgente → Toma esquina > centro > borde
```

**¿Qué métodos tiene?**
- `canWinNextMove(board)` - ¿Puedo ganar ya?
- `isPlayerWinningNextMove(board)` - ¿Va a ganar el jugador?
- `getStrategicMove(board)` - ¿Dónde es mejor jugar?
- `computeMachineMove(board)` - Calcula el movimiento ideal

**Analogía:** Es el "minijuego para que la máquina sea inteligente".

---

### **`src/ui/renderer.js`** 🖼️
**¿Qué es?** El "pintor" de la pantalla

**¿Qué hace?**
- Actualiza los 9 botones con X, O, o vacío
- Muestra "Tu turno" o "Turno máquina"
- Resalta la línea ganadora
- Desactiva/activa el tablero
- Habilita/deshabilita el botón "Nueva Partida"

**Métodos importantes:**
- `renderBoard(board)` - Dibuja el tablero
- `displayStatus(turno, estado, mensaje)` - Muestra mensajes
- `highlightWinningLine(línea)` - Resalta ganador
- `disableBoard()` / `enableBoard()` - Bloquea/desbloquea

**Analogía:** Es la "pantalla del videojuego que actualizamos constantemente".

---

### **`src/ui/event-handler.js`** 👆
**¿Qué es?** El "capturador de clics"

**¿Qué hace?**
- Escucha cuando haces clic en una celda
- Escucha cuando haces clic en "Nueva Partida"
- Previene clics dobles (race conditions)
- Envía el clic al orchestrator

**Métodos:**
- `attachCellListeners(callback)` - Conecta clics de celdas
- `attachResetListener(callback)` - Conecta clic del botón reset
- `setResetEnabled(bool)` - Habilita/deshabilita botón

**Analogía:** Es el "sensor de movimiento que detecta tus acciones".

---

### **`tests/runner.html`** 🧪
**¿Qué es?** El "ejecutador de pruebas"

**¿Cómo funciona?**
1. Carga todos los módulos
2. Carga todas las pruebas
3. Ejecuta cada prueba
4. Muestra en verde ✅ si pasa
5. Muestra en rojo ❌ si falla

**¿Por qué existe?**
Para **verificar que todo funcione correctamente** antes de desplegarlo.

---

### **`tests/*.test.js`** 🧪
**¿Qué son?** Las "pruebas unitarias"

**Estructura:**
```javascript
describe("Mi Módulo", () => {
  it("Debería hacer esto", () => {
    // Preparar
    const board = BoardModule.getBoard();
    
    // Actuar
    BoardModule.placeSymbol(0, "X");
    
    // Verificar
    expect(board[0]).toBe("X");
  });
});
```

**Total de pruebas:** 130+ specs en 4 archivos

---

## 🔄 Cómo Funciona Todo Junto

### Flujo de Ejecución

```
1. NAVEGADOR ABRE index.html
   ↓
2. HTML CARGA (se ve la estructura)
   ↓
3. CSS CARGA (se pone bonito)
   ↓
4. JAVASCRIPT CARGA (7 módulos en orden)
   ↓
5. app.js EJECUTA
   - Adjunta event listeners
   - Inicia primer juego → orchestrator.startGame()
   ↓
6. TÚ HACES CLIC EN UNA CELDA
   ↓
7. event-handler.js CAPTURA el clic
   ↓
8. orchestrator.handlePlayerMove() EJECUTA
   - board.js coloca tu X
   - renderer.js actualiza pantalla
   - rules.js verifica si ganaste
   ↓
9. Si no ganaste:
   - Delay 500-1000ms (máquina "piensa")
   - orchestrator.handleMachineMove() EJECUTA
     - ai.js calcula movimiento
     - board.js coloca O
     - renderer.js actualiza pantalla
     - rules.js verifica si máquina ganó
   ↓
10. Vuelve al paso 6 o termina el juego
```

### Ejemplo de Interacción Completa

```
USUARIO: Hace clic en celda 4 (centro)
  ↓
event-handler detecta clic
  ↓
orchestrator.handlePlayerMove(4)
  ├─ board.placeSymbol(4, 'X')     → X en centro
  ├─ renderer.renderBoard()         → Se ve X
  ├─ rules.checkGameEnd()           → No hay ganador
  ├─ delay 750ms                    → Esperar
  │
  └─ orchestrator.handleMachineMove()
     ├─ ai.computeMachineMove()     → Calcula O en esquina (0)
     ├─ board.placeSymbol(0, 'O')   → O en esquina
     ├─ renderer.renderBoard()      → Se ve O
     └─ rules.checkGameEnd()        → No hay ganador
         ↓
JUEGO CONTINÚA...
```

---

## 🧠 Conceptos Clave

### IIFE (Immediately Invoked Function Expression)
```javascript
const Board = (() => {
  let board = [];  // Privado
  
  return {
    getBoard() { return [...board]; }  // Público
  };
})();
```

**¿Para qué?** Crear variables **privadas** sin contaminar el global scope.

---

### Separación de Concerns
- **game-engine/** = Lógica (sin saber que existe DOM)
- **ui/** = Presentación (sin lógica de negocio)
- **orchestrator.js** = Coordinador (une ambos)

**Beneficio:** Código más limpio, fácil de probar.

---

### Pure Functions (Funciones Puras)
```javascript
const canWin = (board, symbol) => {
  // No modifica 'board'
  // Siempre da mismo resultado con mismo input
  // No tiene efectos secundarios
  return testResult;
};
```

**Beneficio:** Fácil de testear, predecibles.

---

### State Management
```javascript
let gameState = {
  board: [...],
  currentTurn: "PLAYER",
  status: "RUNNING",
  totalMoves: 0,
  winner: null
};
```

**¿Para qué?** Guardar el estado actual del juego en **UN SOLO LUGAR**.

---

### Async/Await
```javascript
const handlePlayerMove = async (cellIndex) => {
  board.placeSymbol(cellIndex, 'X');
  
  // Delay visual
  await new Promise(r => setTimeout(r, 750));
  
  // Después del delay
  await handleMachineMove();
};
```

**¿Para qué?** Hacer operaciones que tomen tiempo sin bloquear la interfaz.

---

## ❓ Preguntas Frecuentes

### P: ¿Por qué hay 7 módulos JavaScript y no 1 solo?
**R:** Para **separar responsabilidades**. Si todo estuviera mezclado:
- Sería difícil entender el código
- Sería difícil de testear
- Sería difícil de mantener
- Los cambios romperían todo

---

### P: ¿Qué significa "IIFE"?
**R:** Un patrón para crear **módulos privados sin contaminar el scope global**. Esto es importante para que no haya conflictos entre variables.

---

### P: ¿Por qué queremos "Pure Functions"?
**R:** Porque son:
- **Predecibles** - Mismo input = Mismo output
- **Testeables** - Fácil hacer pruebas
- **Reutilizables** - No dependen de nada más

---

### P: ¿Qué es "State"?
**R:** La **información actual** del juego:
- ¿Dónde están X y O?
- ¿De quién es el turno?
- ¿Cuántos movimientos haicimos?
- ¿Terminó el juego?

---

### P: ¿Por qué esperamos 500-1000ms antes de que juegue la máquina?
**R:** Para que **parezca que la máquina piensa**. Si jugara instantáneamente, parecería menos realista.

---

### P: ¿Dónde está guardada la información del tablero?
**R:** En `board.js`, dentro de una variable privada llamada `board`. Solo se accede a través de métodos públicos como `getBoard()`, `placeSymbol()`, etc.

---

### P: ¿Cómo se hace flexible el código para diferentes tamaños de pantalla?
**R:** A través de **media queries en CSS**:
```css
@media (max-width: 480px) {
  /* Móvil */
  --cell-size: 44px;
}

@media (min-width: 768px) {
  /* Desktop */
  --cell-size: 90px;
}
```

---

### P: ¿Qué es un test?
**R:** Una **verificación automática** que prueba si algo funciona. Ejemplo:
```javascript
it("Debe colocar X en celda 4", () => {
  board.placeSymbol(4, 'X');
  expect(board.getBoard()[4]).toBe('X');
});
```

---

### P: ¿Cuántos tests hay?
**R:** 130+ tests distribuidos en 4 archivos:
- board.test.js: 40+ tests
- rules.test.js: 40+ tests
- ai.test.js: 28 tests
- orchestrator.test.js: 25 tests

---

### P: ¿Puedo modificar el código?
**R:** **¡Sí!** Para experimentar:
1. Abre `src/game-engine/ai.js`
2. Cambia la estrategia
3. Abre `styles.css` y cambia colores
4. Abre `index.html` y cambia el HTML

---

### P: ¿Qué navegadores funcionan?
**R:** Cualquiera moderno:
- Chrome ✅
- Firefox ✅
- Safari ✅
- Edge ✅

**Requisito:** ES6+ support (todos los modernos lo tienen)

---

## 📞 Aprende Más

**Recursos Útiles:**
- [MDN - HTML](https://developer.mozilla.org/es/docs/Web/HTML)
- [MDN - CSS](https://developer.mozilla.org/es/docs/Web/CSS)
- [MDN - JavaScript](https://developer.mozilla.org/es/docs/Web/JavaScript)
- [JavaScript.info](https://javascript.info/)

---

**¡Ahora entiendes la tecnología detrás del juego!** 🚀
