# UCA&Air · web de la asociación con escenas 3D

![Estado](https://img.shields.io/badge/estado-en%20desarrollo-2ea043) ![Web](https://img.shields.io/badge/web-en%20vivo-2ea043) ![Hecha con](https://img.shields.io/badge/hecha%20con-LIENZO-c6f432)

> La web de **UCA&Air**, la asociación de aeronáutica y aeromodelismo de la Universidad de Cádiz: la flota del club en 3D, sus proyectos y sus competiciones.

### 👉 [Verla en vivo](https://jolly-wind-a8e4.aerouca.workers.dev/)

![Recorrido por la web](assets/demo.gif)

## El problema

El club necesitaba una web que **transmitiera lo que hacemos**: diseñar, fabricar y volar.
Las fotos estáticas no lo cuentan igual que ver los aviones del club en 3D, girando y apareciendo con el scroll, y la asociación no tiene presupuesto para un estudio de diseño.

## Capturas

| Portada | Historial de la flota en 3D |
|---|---|
| ![Portada](assets/portada.jpg) | ![Historial](assets/historial_3d.jpg) |

| Secciones | Móvil |
|---|---|
| ![Sección](assets/seccion_2.jpg) | ![Móvil](assets/movil.jpg) |

## Cómo está hecha

La generé con **[LIENZO](https://github.com/javidimu/lienzo-showcase)**, mi propia herramienta de webs animadas, a partir de los textos, las fotos y los **modelos CAD reales** de los aviones del club. Después la exporté como web estática.

```mermaid
flowchart LR
    CAD["Modelos CAD del club<br/>(STEP / GLB)"] --> L["LIENZO<br/>briefing · dirección de arte ·<br/>escenas 3D · edición"]
    TXT["Textos y fotos"] --> L
    L --> EXP["Exportación estática<br/>AVIF/WebP · fuentes propias ·<br/>GLB optimizados"]
    EXP --> CF["Cloudflare<br/>(sin build, se publica tal cual)"]
    CF --> WEB(("Web en vivo"))
```

- **13 modelos 3D** de aviones, dron, cohete y caja de telemetría, cada uno con su póster para la carga inicial.
- Scroll coreografiado con **GSAP + ScrollTrigger + Lenis**, titulares con **SplitText** y escenas **Three.js**.
- Versión de **movimiento reducido** para quien lo prefiera, **página 404 propia** e imagen para compartir en redes.
- Web 100 % estática: **sin servidor ni base de datos**, y gratis de alojar.

## Stack

LIENZO (generación), HTML/CSS/JS estático, Three.js, GSAP, Lenis y Cloudflare.

## Resultados

- **Publicada y en uso** como web del club.
- **16 MB** en total, de los cuales 13 MB son modelos 3D que se cargan bajo demanda. El HTML inicial pesa **~31 KB**.
- Se probó en escritorio y móvil: 8 secciones, la 404 y el modo de movimiento reducido, todo con capturas.

## Qué aprendí

- Un modelo CAD de un avión real pesa demasiado para la web. Hay que **simplificar, comprimir y mostrar un póster** mientras carga.
- **El movimiento reducido no es opcional**: una web con tanto scroll animado necesita una versión tranquila.
- Hacer una web real para un cliente real (mi propio club) fue la mejor prueba para LIENZO. Muchos de sus arreglos salieron de aquí.

## Estado actual

🟢 **En desarrollo.** La web está en línea y vamos añadiendo proyectos y competiciones de la temporada.

## ¿Por qué no está el código?

La web es pública y se puede ver entera en vivo. Lo que no está publicado es **LIENZO**, la herramienta que la genera: es un proyecto propio en desarrollo y con posibilidades comerciales.

Estoy abierto a **colaborar, licenciarlo o hacer una web parecida** para otra asociación o proyecto.

## Contacto

Si te interesa este proyecto o algo parecido, escríbeme:

- ✉️ **frjadimu06@gmail.com**
- 💼 [LinkedIn · Francisco Javier Díaz Muñoz](https://www.linkedin.com/in/francisco-javier-d%C3%ADaz-mu%C3%B1oz-183b7a363/)

---

<sub>Parte de mi portfolio → [github.com/javidimu](https://github.com/javidimu)</sub>
