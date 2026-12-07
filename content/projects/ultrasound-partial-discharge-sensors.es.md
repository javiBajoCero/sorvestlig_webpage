---
title: "Ultrasound Partial Discharge sensors for substations"
date: 2026-09-23
translationKey: "project-ultrasound-pd-1"
description: "Sensores de ultrasonido en red que detectan descargas parciales en transformadores de potencia de forma temprana. Buscamos socios piloto TSO y DSO en Noruega y la UE."
---

<div class="project-hero">
  <p class="project-lead">Desarrollamos sensores de ultrasonido que detectan descargas parciales en transformadores de potencia de forma temprana, antes de que se conviertan en una averia. Las primeras unidades estan pensadas para produccion a pequena escala y despliegues piloto con TSOs y DSOs de Noruega y del resto de la UE.</p>
  <img class="funding-badge" src="/images/projects/innovation-norway-en.png" alt="Powered by Innovation Norway" />
</div>

<dl class="project-facts">
  <div><dt>Aplicacion</dt><dd>Monitorizacion de descargas parciales en transformadores de potencia</dd></div>
  <div><dt>Rango de tension</dt><dd>12-132 kV distribucion<br>300-420 kV transmision</dd></div>
  <div><dt>Hardware</dt><dd>STM32U385, un solo PCB, Ethernet PoE</dd></div>
  <div><dt>Estado</dt><dd>Prototipo funcional, siguiente paso validacion en laboratorio AT</dd></div>
</dl>

## El problema

Las companias electricas necesitan una monitorizacion de estado fiable y deteccion temprana de fallos en sus transformadores de potencia, aislados en aceite o en aire, desde instalaciones de transmision hasta transformadores de distribucion.

Lo dificil no suele ser el sensor en si, sino integrar hardware nuevo en los sistemas SCADA y de monitorizacion existentes, que suelen ser complejos y dificiles de adaptar.

## Nuestro enfoque

Disenamos y construimos toda la cadena nosotros mismos: la placa del sensor, el firmware y el software de adquisicion.

La placa actual integra en un solo PCB el front-end del microfono, un microcontrolador STM32U385 y Ethernet PoE. Un solo cable Ethernet da al sensor alimentacion y datos a la vez, asi que se conecta a la red que ya existe en la subestacion, sin cableado extra.

<div class="project-media">
  <figure class="project-figure">
    <img src="/gifs/PD_python.gif" alt="Herramienta de adquisicion en Python mostrando el espectro y espectrograma de ultrasonido en directo" loading="lazy" />
    <figcaption>Nuestra herramienta de adquisicion en Python, siguiendo el espectro y el espectrograma de ultrasonido en tiempo real.</figcaption>
  </figure>
  <figure class="project-figure project-figure--video">
    <video src="/videos/pcb-singleboard-3d-preview.mp4" autoplay muted loop playsinline aria-label="Vista previa 3D del PCB de una sola placa"></video>
    <figcaption>Vista previa 3D de la placa: front-end del microfono, microcontrolador STM32 y red PoE.</figcaption>
  </figure>
</div>

<aside class="project-cta">
  <p class="project-cta__label">Siguiente paso</p>
  <p>El prototipo funciona en el banco de pruebas. Lo siguiente es validarlo en un laboratorio de alta tension real y despues instalar los primeros pilotos. Si operas transformadores o un laboratorio de ensayos de alta tension y quieres evaluar el sensor, nos encantaria hablar contigo.</p>
  <a class="project-cta__button" href="mailto:javier@sorvestlig.com?subject=Sensor%20de%20descargas%20parciales%20por%20ultrasonido">Contactanos</a>
</aside>
