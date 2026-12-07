---
title: "Ultrasound Partial Discharge sensors for substations"
date: 2026-09-23
translationKey: "project-ultrasound-pd-1"
description: "Nettverkstilkoblede ultralydsensorer som oppdager delvis utladning i krafttransformatorer tidlig. Vi ser etter TSO- og DSO-pilotpartnere i Norge og EU."
---

<div class="project-hero">
  <p class="project-lead">Vi utvikler ultralydsensorer som oppdager delvis utladning i krafttransformatorer tidlig, for det blir en feil. De forste enhetene er rettet mot smaskala produksjon og pilotutrullinger hos TSO-er og DSO-er i Norge og resten av EU.</p>
  <img class="funding-badge" src="/images/projects/innovation-norway-no.png" alt="Sammen med Innovasjon Norge" />
</div>

<dl class="project-facts">
  <div><dt>Bruksomrade</dt><dd>Overvaking av delvis utladning i krafttransformatorer</dd></div>
  <div><dt>Spenningsniva</dt><dd>12-132 kV distribusjon<br>300-420 kV transmisjon</dd></div>
  <div><dt>Maskinvare</dt><dd>STM32U385, ett kretskort, PoE Ethernet</dd></div>
  <div><dt>Status</dt><dd>Fungerende prototype, neste steg er validering i hoyspenningslab</dd></div>
</dl>

## Problemet

Nettselskaper trenger palitelig tilstandsovervaking og tidlig feildeteksjon i krafttransformatorene sine, enten de er olje- eller luftisolerte, fra transmisjonsanlegg ned til distribusjonstransformatorer.

Det vanskelige er sjelden selve sensoren. Det er a fa ny maskinvare inn i eksisterende SCADA- og overvakingssystemer, som ofte er komplekse og trege a tilpasse.

## Var tilnaerming

Vi designer og bygger hele kjeden selv: sensorkortet, fastvaren og innsamlingsprogramvaren.

Dagens kort samler mikrofon-frontend, en STM32U385-mikrokontroller og PoE Ethernet pa ett kretskort. En Ethernet-kabel gir sensoren bade strom og data, sa den kobles rett pa nettverket nettstasjonen allerede har, uten ekstra kabling.

<div class="project-media">
  <figure class="project-figure">
    <img src="/gifs/PD_python.gif" alt="Egenutviklet Python-verktoy som viser ultralydspekteret og spektrogrammet i sanntid" loading="lazy" />
    <figcaption>Vart egenutviklede Python-verktoy for datainnsamling, som folger ultralydspekteret og spektrogrammet i sanntid.</figcaption>
  </figure>
  <figure class="project-figure project-figure--video">
    <video src="/videos/pcb-singleboard-3d-preview.mp4" autoplay muted loop playsinline aria-label="3D-forhandsvisning av enkeltkortet"></video>
    <figcaption>3D-forhandsvisning av kortet: mikrofon-frontend, STM32-mikrokontroller og PoE-nettverk.</figcaption>
  </figure>
</div>

<aside class="project-cta">
  <p class="project-cta__label">Neste steg</p>
  <p>Prototypen fungerer pa benken. Neste steg er validering i et ekte hoyspenningslaboratorium, deretter de forste pilotinstallasjonene. Drifter du transformatorer eller et hoyspenningslaboratorium og vil teste sensoren, horer vi gjerne fra deg.</p>
  <a class="project-cta__button" href="mailto:javier@sorvestlig.com?subject=Ultralydsensor%20for%20delvis%20utladning">Ta kontakt</a>
</aside>
