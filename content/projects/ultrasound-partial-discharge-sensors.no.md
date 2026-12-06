---
title: "Ultrasound Partial Discharge sensors for substations"
date: 2026-09-23
translationKey: "project-ultrasound-pd-1"
---

<img class="funding-banner" src="/images/projects/innovation-norway-no.png" alt="Sammen med Innovasjon Norge" />

## Oversikt

Selskapet utvikler ultralydsensorer for delvis utladning i krafttransformatorer (nettstasjoner), med et innledende fokus pa smaskala produksjon og pilotutrullinger.

Malet er a samarbeide med TSO-er og relevante DSO-er i Norge og i resten av EU som er interessert i a teste og evaluere ny sensorteknologi i egen drift.

## Kundebehov

Palitelig tilstandsovervaking og tidlig feildeteksjon i krafttransformatorer (olje- eller luftisolerte), fra transmisjonsanlegg (300-420 kV) til distribusjonstransformatorer (12-132 kV).

## Nokkelutfordring

En nokkelutfordring i dette markedet er ikke bare selve sensormaskinvaren, men vellykket integrasjon med eksisterende oppblaste SCADA- og overvakingssystemer, som ofte er komplekse og vanskelige a tilpasse.

## Tilnaerming

Vi designer og bygger alt selv: sensorkortet, fastvaren og innsamlingsprogramvaren.

Dagens kort samler mikrofon-frontend, en STM32U385-mikrokontroller og PoE-nettverk pa ett og samme kretskort. Ett Ethernet-kabel gir sensoren bade strom og data, sa den kobles rett pa nettverket nettstasjonen allerede har, uten ekstra kabling.

Det som fortsatt mangler er validering i et ekte hoyspenningslaboratorium.

<figure class="project-figure">
  <img src="/gifs/PD_python.gif" alt="Egenutviklet Python-verktoy som viser ultralydspekteret og spektrogrammet i sanntid" />
  <figcaption>Vart egenutviklede Python-verktoy for datainnsamling, som sporer ultralydspekteret og spektrogrammet i sanntid.</figcaption>
</figure>

<figure class="project-figure project-figure--video">
  <video src="/videos/pcb-singleboard-3d-preview.mp4" autoplay muted loop playsinline controls aria-label="3D-forhandsvisning av enkeltkort-PCB-designet">
    Nettleseren din stotter ikke video-elementet.
  </video>
  <figcaption>3D-forhandsvisning av enkeltkortet vart: mikrofon-frontend, STM32-mikrokontroller og PoE-nettverk pa ett kort.</figcaption>
</figure>

