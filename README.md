<p align="center">
  <img src="docs/img/cover.png" alt="MR- Nosotras, las brujas · sistema para Foundry VTT" width="100%">
</p>

<p align="center">
  <a href="https://github.com/ManuRomera"><img alt="Manu Romera · Digital RPG Design" src="https://raw.githubusercontent.com/ManuRomera/ManuRomera/main/badges/mr-firma.svg" height="28"></a>
  <a href="https://github.com/ManuRomera/mr-nosotras-las-brujas/releases/latest"><img alt="Última versión" src="https://img.shields.io/github/v/release/ManuRomera/mr-nosotras-las-brujas?style=for-the-badge&color=c9a227&labelColor=2a1740&label=versi%C3%B3n"></a>
  <a href="https://github.com/ManuRomera/mr-nosotras-las-brujas/releases"><img alt="Descargas" src="https://raw.githubusercontent.com/ManuRomera/ManuRomera/main/badges/descargas/mr-nosotras-las-brujas.svg"></a>
  <img alt="Foundry VTT 13 y 14" src="https://img.shields.io/badge/Foundry_VTT-13_%E2%80%93_14-5b2a6e?style=for-the-badge&labelColor=2a1740">
  <img alt="Licencia MIT" src="https://img.shields.io/badge/c%C3%B3digo-MIT-b04a6d?style=for-the-badge&labelColor=2a1740">
  <img alt="En español" src="https://img.shields.io/badge/idioma-espa%C3%B1ol-4b6d3b?style=for-the-badge&labelColor=2a1740">
</p>

<h3 align="center">Un pueblo pequeño, una Hermana acusada y siete horas para descubrir quién la está envenenando con sospechas.</h3>

<p align="center">
  El juego de rol narrativo de <b>Hernán D'Andreis</b> y <b>Keith Monardes</b> (<a href="https://primigenia-austral.itch.io/nosotras-las-brujas">Primigenia Austral</a>), listo para jugar en Foundry VTT: <b>tarot completo de 78 cartas</b>, el <b>mesa de La Jueza</b> que te dice qué toca hacer, sospechas boca abajo, Laudes y seguridad en mesa.
</p>

<p align="center">
  <a href="https://github.com/ManuRomera/mr-nosotras-las-brujas/releases/latest/download/mr-nosotras-las-brujas.zip"><img alt="Descargar" src="https://img.shields.io/badge/%E2%AC%87_Descargar_el_sistema-c9a227?style=for-the-badge&labelColor=c9a227&color=2a1740" height="44"></a>
  &nbsp;
  <a href="https://manuromera.github.io/mr-nosotras-las-brujas/"><img alt="Ver la página" src="https://img.shields.io/badge/Ver_la_p%C3%A1gina-5b2a6e?style=for-the-badge&labelColor=5b2a6e&color=2a1740" height="44"></a>
</p>

---

## Instalar en 20 segundos

En Foundry: **Configuración → Sistemas de juego → Instalar sistema**, pega el manifiesto y pulsa *Instalar*. Se actualiza desde ahí mismo cada vez que haya versión nueva.

```
https://github.com/ManuRomera/mr-nosotras-las-brujas/releases/latest/download/system.json
```

> **Necesitas el manual del juego.** Este sistema es una ayuda de mesa: automatiza el ritual (cartas, escenas, recuento), no sustituye al libro. Consíguelo en [itch.io](https://primigenia-austral.itch.io/nosotras-las-brujas).

## El tarot, hecho a mano

Las **78 cartas** son de xilografía a color, con el arcano, el número y el nombre en la propia carta: ilustraciones propias para los 22 mayores, los 16 cortes y los 4 ases; los demás menores llevan sus glifos de palo, con el número exacto. Los 19 mayores y los 56 menores son mazos de Foundry; La Estrella, El Sol y La Luna son los marcadores de las horas.

<p align="center"><img src="docs/img/baraja.webp" alt="Una muestra de la baraja" width="100%"></p>

> **Pasa el cursor por cualquier carta** (chat, mesa, fichas, mazos) y se amplía en toda su magnitud.

## La mesa de La Jueza: toda la pantalla, siempre sabes qué toca

No hay ventana: **la mesa ocupa toda la pantalla** sobre la escena de fondo. Arriba la hora y las siete horas, en el centro las cartas de la escena, a los lados las Hermanas y las sospechas, y una columna de botones junto a los controles de Foundry. El ojo de la cabecera la oculta y deja solo la escena.

<p align="center"><img src="docs/img/mesa-escena.webp" alt="La mesa de La Jueza en Sexta, sobre la escena de fondo, con las cartas robadas en el chat" width="100%"></p>

<p align="center"><img src="docs/img/mesa-lupa.webp" alt="Una carta ampliada con la lupa" width="100%"><br><sub>Pasa el cursor por una carta y se amplía en toda su magnitud.</sub></p>

- **Tira de las siete horas** (Prima, Sexta, Vísperas, Completas, Maitines, Laudes y Final) con su marcador; campanadas al cambiar.
- **«Ahora»**: una barra que propone el siguiente paso con su botón. Abre escena, elige quién actúa, roba los mayores, termina, pasa de hora, revela en Laudes y publica la sentencia.
- **Escena**: objetivo, lugar y PNJ; el mayor de cada Hermana ordenado por número —dominante, segundo, detalle— con el concepto a la vista y la inversión de La Jueza (una por Hermana, sin recuperarlas).
- **Sospechas**: la primera de cada Hermana se conserva y la segunda se entrega boca abajo, con destinataria propuesta. Nadie la mira hasta Laudes.
- **Laudes**: revela, suma —lo entregado suma a quien lo recibe— y acusa al máximo; con empate, a todas. Avisa si falta alguien por robar.
- **Prima**: sorteo de vínculos (y quién empieza) y cuenta atrás de diez minutos para el recuerdo.

<p align="center"><img src="docs/img/mesa-laudes.webp" alt="Recuento de Laudes con las acusadas" width="100%"></p>

## Fichas con papel y tinta

**Hermana**, **PNJ** y **Pueblo**: las frases de la hoja, los vínculos con la carta del arcano a la vista (y su pregunta con el nombre ya puesto), las sospechas robadas y recibidas, sello de *Acusada* o *La cautiva*, retrato en arco con encuadre (diez retratos propios para empezar), estampa de tinta de «Acusada» y «La cautiva", modo compacto y memoria de posición. Con **modo oscuro** si lo prefieres.

<p align="center">
  <img src="docs/img/hoja-clara.webp" alt="Ficha de Hermana en papel" width="46%">
  &nbsp;
  <img src="docs/img/hojas-oscuras.webp" alt="Fichas de PNJ y de pueblo en modo oscuro" width="50%">
</p>

## Escenarios listos

Un compendio con **8 escenas** ilustradas (la plaza, la iglesia, la sacristía, el molino viejo, la ermita, el bosque, el camino del cementerio y el calabozo) para mostrar a la mesa. El botón de la imagen de la mesa activa la que quieras para toda la mesa, y un ajuste la cambia sola con cada hora.

<p align="center"><img src="docs/img/escenarios/plaza-pueblo.webp" alt="La plaza del pueblo" width="32%"> <img src="docs/img/escenarios/molino-viejo.webp" alt="El molino viejo" width="32%"> <img src="docs/img/escenarios/iglesia-nave.webp" alt="La iglesia" width="32%"></p>

## Tutorial guiado

<p align="center"><img src="docs/img/tutorial.webp" alt="El tutorial guiado señalando la columna de herramientas de la mesa" width="100%"></p>

La primera vez, el sistema te ofrece un **tutorial guiado** (como el de Foundry): un paseo por la mesa, las fichas y las cartas para quien dirige, y otro para las Hermanas. Lo encuentras en Configuración → Tutorial guiado y en Configuración → Tours.

## Pensado para jugar con cuidado

La partida trata de persecución, misoginia y ejecución. El botón **Seguridad** abre **Pausa**, **Velo** y **Tarjeta X** —anónimas, a toda la mesa al instante— y las **líneas y velos** acordados.

<p align="center"><img src="docs/img/seguridad.webp" alt="Panel de seguridad en mesa" width="42%"></p>

Además: icono de **accesibilidad** en cada ventana (tamaño del texto, alto contraste, modo oscuro, fuente de alta legibilidad, sin movimiento), **sonido ambiente** sintetizado (opcional) y un **diagnóstico** que revisa mazos, imágenes y partida y deja un informe para copiar.

## Ajustes que importan

El dossier de reglas marca varios puntos «a verificar con el original»; el sistema los deja a tu mesa en lugar de decidirlos:

| Ajuste | Para qué |
|---|---|
| Valores de las figuras | Sota, Caballero, Dama y Rey (11–14 por defecto) |
| Robos por Hermana | Dos por defecto: una para conservar y otra para entregar |
| Destinatarias | Solo otras Hermanas, o también la acusada inicial |
| Dado opcional de 1d6 | Las seis respuestas de La Jueza |

## Para quien quiera mirar dentro

```bash
npm run check    # sintaxis, JSON, rutas, 78 cartas y plantillas
npm test         # reglas puras (node:test)
npm run build    # compila las ayudas a packs/ (con Foundry cerrado)
npm run tarot    # recompone las 78 cartas (marco, numeral, nombre e ilustración)
npm run arte     # importa un zip de arte nuevo (ver scripts/importar-arte.py)
```

Foundry 13 y 14 con `ApplicationV2`, `TypeDataModel` y un único `module/compat.mjs` para lo que cambia entre versiones. La auditoría de reglas y automatismos está en [`docs/AUDITORIA.md`](docs/AUDITORIA.md); los cambios, en [`CHANGELOG.md`](CHANGELOG.md).

## Créditos y licencia

*Nosotras, las brujas* es de **Hernán D'Andreis** y **Keith Monardes**, con ilustraciones de Ferenike, publicado por **Primigenia Austral**. Este sistema es una implementación no oficial de **Manu Romera** y no tiene relación con la editorial: si lo piden, se retira. Ver [`NOTICE.md`](NOTICE.md).

Las tablas del manual se incluyen con permiso y quedan fuera de la licencia MIT. El código y el arte son [MIT](LICENSE); el arte se generó con IA a partir de una dirección de arte propia, sin material de terceros; las tipografías IM Fell y Caveat, [OFL](fonts/OFL.txt).

<p align="center"><sub>MR- · Manu Romera · Digital RPG Design</sub></p>
