---
title: "Ultrasound Partial Discharge sensors for substations"
date: 2026-09-23
translationKey: "project-ultrasound-pd-1"
---

<img class="funding-banner" src="/images/projects/innovation-norway-en.png" alt="Powered by Innovation Norway" />

## Overview

The company develops partial discharge ultrasound sensors for power transformers in substations, with an initial focus on small-scale production and pilot deployments.

The goal is to collaborate with TSOs and relevant DSOs in Norway and across the EU interested in testing and evaluating new sensor technology in-house.

## Customer need

Reliable condition monitoring and early fault detection in power transformers (oil- or air-insulated), covering everything from transmission-level installations (300-420 kV) to distribution-level transformers (12-132 kV).

## Key challenge

A key challenge in this market is not only the sensor hardware itself, but successful integration with existing bloated SCADA and monitoring systems, which are often complex and difficult to adapt.

## Approach

We design and build everything ourselves: the sensor PCB, the firmware, and the acquisition software.

The current board puts the microphone front-end, an STM32U385 microcontroller, and PoE Ethernet networking on a single PCB. One Ethernet cable gives the sensor both power and data, so it drops into a substation's existing network without extra wiring.

What's still missing is validation in a real high-voltage lab.

<figure class="project-figure">
  <img src="/gifs/PD_python.gif" alt="In-house Python acquisition tool showing a live ultrasound spectrum and spectrogram" />
  <figcaption>Our in-house Python acquisition tool tracking the ultrasound spectrum and spectrogram in real time.</figcaption>
</figure>

<figure class="project-figure project-figure--video">
  <video src="/videos/pcb-singleboard-3d-preview.mp4" autoplay muted loop playsinline controls aria-label="3D preview of the single-board PCB design">
    Your browser does not support the video tag.
  </video>
  <figcaption>3D preview of our single-board PCB: microphone front-end, STM32 microcontroller, and PoE networking on one board.</figcaption>
</figure>

