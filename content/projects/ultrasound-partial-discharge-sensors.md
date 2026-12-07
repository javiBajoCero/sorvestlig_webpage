---
title: "Ultrasound Partial Discharge sensors for substations"
date: 2026-09-23
translationKey: "project-ultrasound-pd-1"
description: "Networked ultrasound sensors that catch partial discharge in power transformers early. Looking for TSO and DSO pilot partners in Norway and the EU."
---

<div class="project-hero">
  <p class="project-lead">We are building ultrasound sensors that catch partial discharge in power transformers early, before it turns into a fault. The first units are aimed at small-scale production and pilot deployments with TSOs and DSOs in Norway and across the EU.</p>
  <img class="funding-badge" src="/images/projects/innovation-norway-en.png" alt="Powered by Innovation Norway" />
</div>

<dl class="project-facts">
  <div><dt>Application</dt><dd>Partial discharge monitoring in power transformers</dd></div>
  <div><dt>Voltage range</dt><dd>12-132 kV distribution<br>300-420 kV transmission</dd></div>
  <div><dt>Hardware</dt><dd>STM32U385, single PCB, PoE Ethernet</dd></div>
  <div><dt>Status</dt><dd>Working prototype, HV lab validation next</dd></div>
</dl>

## The problem

Utilities need reliable condition monitoring and early fault detection in their power transformers, whether oil- or air-insulated, from transmission-level installations down to distribution transformers.

The hard part is usually not the sensor itself. It is getting new hardware to fit into existing SCADA and monitoring systems, which tend to be complex and slow to adapt.

## Our approach

We design and build the whole chain in-house: the sensor PCB, the firmware, and the acquisition software.

The current board puts the microphone front-end, an STM32U385 microcontroller and PoE Ethernet on a single PCB. One Ethernet cable gives the sensor both power and data, so it connects to the network a substation already has, with no extra wiring.

<div class="project-media">
  <figure class="project-figure">
    <img src="/gifs/PD_python.gif" alt="In-house Python acquisition tool showing a live ultrasound spectrum and spectrogram" loading="lazy" />
    <figcaption>Our in-house Python acquisition tool, tracking the ultrasound spectrum and spectrogram in real time.</figcaption>
  </figure>
  <figure class="project-figure project-figure--video">
    <video src="/videos/pcb-singleboard-3d-preview.mp4" autoplay muted loop playsinline aria-label="3D preview of the single-board PCB design"></video>
    <figcaption>3D preview of the single board: microphone front-end, STM32 microcontroller and PoE networking.</figcaption>
  </figure>
</div>

<aside class="project-cta">
  <p class="project-cta__label">Next step</p>
  <p>The prototype works on the bench. Next is validation in a real high-voltage lab, followed by pilot installations. If you operate transformers or run an HV test facility and want to evaluate the sensor, we would like to hear from you.</p>
  <a class="project-cta__button" href="mailto:javier@sorvestlig.com?subject=Ultrasound%20PD%20sensor%20pilot">Get in touch</a>
</aside>
