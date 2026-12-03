# 🎮 Triqui en consola

Juego de triqui (tic-tac-toe) para dos jugadores en la consola.

## Características

- 🎲 **Selección Aleatoria de Turnos:** Utiliza la librería `random` para decidir de forma justa qué jugador ("X" o "O") comienza la partida.
- 📐 **Estructura de Matriz 3x3:** Renderizado dinámico del tablero en consola utilizando comprensión de listas en Python.
- 🛡️ **Validación de Intervalos y Coordenadas:** Control estricto de entradas para evitar errores si el usuario ingresa valores fuera del rango (1 a 3) o casillas ya ocupadas.
- 🏆 **Detección de Ganador y Empate:** Algoritmo que evalúa filas, columnas y diagonales en tiempo real tras cada jugada.

## Instalación

Solo necesitas Python 3; no tiene dependencias.

```bash
git clone https://github.com/IamNotReal12/Tic-Toc.git
cd Tic-Toc
```

## Ejecución

```bash
python juego_gato.py
```

Se juega indicando fila y columna con números del 1 al 3.

## Licencia

[MIT](LICENSE)
