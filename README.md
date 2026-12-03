# Pole Position Control

App web para llevar el control de las carreras del juego de mesa **Pole Position** (do it games) desde el móvil.

Un solo archivo (`index.html`), sin dependencias ni compilación: ábrelo en el navegador o publícalo en cualquier hosting estático (por ejemplo GitHub Pages).

## Qué hace

- **Clasificación Q1–Q3** (reglamento 3.1): juegos de neumáticos según el clima, tres tiradas por sesión, eliminaciones, desempates con el dado negro y parrilla automática. La pole suma 1 punto en el campeonato.
- **Salida**: parrilla y neumático de salida de cada piloto.
- **Carrera**: torre de posiciones con los 6 colores (Rojo, Naranja, Lila, Verde, Azul, Amarillo), reloj de turno, y por cada turno: dado usado, PH gastados (repeticiones y otros), motor y frenos forzados, casillas avanzadas, paso por meta y entrada en boxes con cambio de neumático.
- **Reglas aplicadas**: desgaste según clima, recuperación en boxes (+1 motor, +1 freno, +4 PH), aviso de salida de pista con lluvia, juegos usados guardados.
- **Editar cualquier turno**: todo lo posterior se recalcula.
- **Terminar la carrera cuando se quiera**, con NF / descalificados.
- **Campeonatos abiertos**: puntos 10-8-6-5-4-3 y 15-12-9-7-5-3 en la carrera marcada como última, desempate por victorias, desgaste de motor opcional (15.1).
- **Borrar** carreras y campeonatos.

## Dónde se guardan los datos

- Abierto como artefacto de Claude con sesión iniciada: en la cuenta de cada persona (privado).
- Abierto en cualquier otro sitio: en el `localStorage` del navegador de ese dispositivo.

Los datos de ejemplo ("Copa de ejemplo") aparecen solo la primera vez y se pueden borrar.
