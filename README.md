# UCA&Air: web de la asociación con escenas 3D

![Estado](https://img.shields.io/badge/estado-en%20desarrollo-2ea043) ![Web](https://img.shields.io/badge/web-en%20producción-2ea043) ![Generada con](https://img.shields.io/badge/generada%20con-LIENZO-c6f432)

Web oficial de **UCA&Air**, la asociación de aeronáutica y aeromodelismo de la Universidad de Cádiz. Presenta la flota del club en 3D, sus proyectos y sus competiciones.

**[Ver la web en producción](https://jolly-wind-a8e4.aerouca.workers.dev/)**

![Recorrido por la web](assets/demo.gif)

## Problema

La asociación necesitaba una web que transmitiera su actividad: diseño, fabricación y vuelo de aeronaves. Las fotografías estáticas no muestran ese trabajo con la misma claridad que los modelos reales del club en 3D, y la asociación no dispone de presupuesto para contratar un estudio de diseño.

## Capturas

| Portada | Historial de la flota en 3D |
|---|---|
| ![Portada](assets/portada.jpg) | ![Historial](assets/historial_3d.jpg) |

| Secciones | Vista móvil |
|---|---|
| ![Sección](assets/seccion_2.jpg) | ![Móvil](assets/movil.jpg) |

## Desarrollo

La web se generó con **[LIENZO](https://github.com/javidimu/lienzo-showcase)**, mi herramienta de generación de webs animadas. Partió de los textos, las fotografías y los **modelos CAD reales** de las aeronaves del club, y se exportó como web estática.

```mermaid
flowchart LR
    CAD["Modelos CAD del club<br/>(STEP / GLB)"] --> L["LIENZO<br/>briefing · dirección de arte ·<br/>escenas 3D · edición"]
    TXT["Textos y fotografías"] --> L
    L --> EXP["Exportación estática<br/>AVIF/WebP · fuentes propias ·<br/>GLB optimizados"]
    EXP --> CF["Cloudflare<br/>(publicación directa, sin build)"]
    CF --> WEB(("Web en producción"))
```

- **13 modelos 3D** (aviones, dron, cohete y caja de telemetría), cada uno con una imagen previa para la carga inicial.
- Scroll coreografiado con **GSAP, ScrollTrigger y Lenis**, titulares con **SplitText** y escenas **Three.js**.
- Versión de **movimiento reducido**, **página 404 propia** e imagen para redes sociales.
- Web completamente estática: **sin servidor ni base de datos**, con coste de alojamiento nulo.

## Stack

LIENZO (generación), HTML/CSS/JS estático, Three.js, GSAP, Lenis y Cloudflare.

## Resultados

- **Publicada y en uso** como web oficial del club.
- **16 MB** en total, de los cuales 13 MB corresponden a modelos 3D cargados bajo demanda. El HTML inicial ocupa **unos 31 KB**.
- Validada en escritorio y móvil con captura de cada vista: 8 secciones, la página 404 y el modo de movimiento reducido.

## Conclusiones técnicas

- Un modelo CAD de una aeronave real es demasiado pesado para la web. Hay que **simplificarlo, comprimirlo y mostrar una imagen previa** durante la carga.
- **El modo de movimiento reducido es imprescindible** en una web con tanto scroll animado.
- Desarrollar una web real para un cliente real fue la mejor validación de LIENZO. Muchas de sus mejoras surgieron de este proyecto.

## Estado

**En desarrollo.** La web está en producción y se actualiza con los proyectos y competiciones de la temporada.

## ¿Por qué no está el código?

La web es pública y puede consultarse íntegramente en producción. Lo que no se publica es **LIENZO**, la herramienta que la genera, que es un proyecto propio en desarrollo.

Bajo petición, puedo hacer una demostración técnica o estudiar colaboraciones y licencias.

## Contacto

- Correo: [frjadimu06@gmail.com](mailto:frjadimu06@gmail.com)
- LinkedIn: [Francisco Javier Díaz Muñoz](https://www.linkedin.com/in/francisco-javier-d%C3%ADaz-mu%C3%B1oz-183b7a363/)

---

<sub>Portfolio: [github.com/javidimu](https://github.com/javidimu)</sub>
