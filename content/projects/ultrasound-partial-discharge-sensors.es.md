---
title: "Ultrasound Partial Discharge sensors for substations"
date: 2026-09-23
translationKey: "project-ultrasound-pd-1"
---

<img class="funding-banner" src="/images/projects/innovation-norway-en.png" alt="Powered by Innovation Norway" />

## Resumen

La empresa desarrolla sensores de ultrasonido para deteccion de descargas parciales en transformadores de potencia (subestaciones), con un enfoque inicial en produccion a pequena escala y despliegues piloto.

El objetivo es colaborar con TSOs y DSOs relevantes de Noruega y de toda la UE interesados en probar y evaluar nueva tecnologia de sensores en sus propias instalaciones.

## Necesidad del cliente

Monitorizacion de estado fiable y deteccion temprana de fallos en transformadores de potencia (aislados en aceite o en aire), desde instalaciones de transmision (300-420 kV) hasta transformadores de distribucion (12-132 kV).

## Reto clave

Un reto clave en este mercado no es solo el hardware del sensor en si, sino la integracion exitosa con sistemas SCADA y de monitorizacion existentes, a menudo complejos y dificiles de adaptar.

## Enfoque

Disenamos y construimos todo nosotros mismos: la placa del sensor, el firmware y el software de adquisicion.

La placa actual integra en un solo PCB el front-end del microfono, un microcontrolador STM32U385 y la red PoE. Un solo cable Ethernet da al sensor alimentacion y datos a la vez, asi que se conecta directamente a la red que ya existe en la subestacion, sin cableado extra.

Lo que todavia falta es validarlo en un laboratorio de alta tension real.

<figure class="project-figure">
  <img src="/gifs/PD_python.gif" alt="Herramienta de adquisicion en Python desarrollada in-house, mostrando el espectro y espectrograma de ultrasonido en directo" />
  <figcaption>Nuestra herramienta de adquisicion en Python, desarrollada in-house, siguiendo el espectro y el espectrograma de ultrasonido en tiempo real.</figcaption>
</figure>

<figure class="project-figure project-figure--video">
  <video src="/videos/pcb-singleboard-3d-preview.mp4" autoplay muted loop playsinline controls aria-label="Vista previa 3D del diseno del PCB de una sola placa">
    Tu navegador no soporta la etiqueta de video.
  </video>
  <figcaption>Vista previa 3D de nuestro PCB de una sola placa: front-end del microfono, microcontrolador STM32 y red PoE en una misma placa.</figcaption>
</figure>

