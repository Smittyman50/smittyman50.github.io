---
layout: default
last_updated: 2026-12-12
---

[← Back to Home](./index.md)

# Amateur Radio

This page outlines my amateur radio setup, how the radios tie into my computers and home lab, and the software I use for HF digital modes and APRS. Each radio in the station fills a specific role across HF and VHF/UHF operation.

<iframe
  src="./diagrams/radio/ham-shack.html?present=1"
  title="Ham Shack: Radios, Antennas and Software (interactive diagram)"
  loading="lazy"
  style="display: block; width: 100%; max-width: 1191px; aspect-ratio: 1191 / 1040; height: auto; margin: 0 auto; border: 0; border-radius: 8px;"
></iframe>

*Click any component for details. [Open the diagram full screen](./diagrams/radio/ham-shack.html).*

---

## Radio Equipment

### HF Radios

- **Icom IC-7300** – My primary HF radio for FT8/FT4, SSB, and general operation. This is the rig I use with WSJT-X in the shack.  
- **Xiegu G90** – A portable HF rig used for mobile and field operation. I occasionally run digital modes with it, but it’s mainly for portable work.

### VHF/UHF Radios

- **Kenwood TM-D700A** – Used for local repeaters, simplex, and general VHF/UHF activity.  
- **Yaesu FTM-3200DR** – Dedicated APRS radio paired with Graywolf through a Digirig Mobile for packet decoding and iGate functions.

### Antennas and Feedlines
- HF wire antennas and tuners  
- Dual-band antennas for VHF/UHF and APRS  
- Proper grounding and feedline routing  

---

## Digital Modes and Data Work

### HF Digital Modes (WSJT-X)

WSJT-X runs on my lab systems and interfaces with the **IC-7300** for FT8/FT4 and other HF digital modes.

The **G90** is used for portable digital work when needed but is not part of the main digital setup.

### APRS and Packet (Graywolf)

[Graywolf](https://github.com/chrissnell/graywolf) operates alongside the **FTM-3200DR** for APRS and packet work. It replaced Direwolf and bundles everything the station needs in one service, managed from a browser.

This setup includes:
- Digirig Mobile USB audio and CAT interface  
- Graywolf's software modem for AFSK decoding  
- Digipeater and APRS-IS iGate  
- APRS messaging and a live station map  

The **TM-D700A** is used for monitoring and voice, not APRS.

---

## Integration with the Home Network

Digital-mode applications run on Raspberry Pis or lab systems.

Key points:
- RF → radio → Digirig or USB audio → Graywolf or WSJT-X
- Packet forwarding and monitoring inside the lab

---

## Future Expansion
- Additional HF automation  
- APRS telemetry  
- SDR receiver improvements  
- More packet-processing workflows  

---

## LoRa and ISM-Band Experiments

In addition to amateur radio, I also experiment with low-power LoRa nodes in the ISM bands. This isn’t part of my licensed HF or VHF/UHF activity, but it fits naturally alongside the rest of my RF and packet work.

My LoRa projects focus on:
- Building and testing low-power LoRa nodes  
- Evaluating link reliability around the property  
- Comparing different spreading factors and data rates  
- Measuring range, SNR, and general behavior in real conditions  

LoRa nodes report into my home lab, where I can monitor behavior, log received frames, and evaluate how well different configurations perform. Over time, I expect to expand this into more structured telemetry and data collection, but for now it remains an RF-focused experimentation platform rather than an application stack.

<div class="page-footer">
  <a class="page-back" href="{{ '/' | relative_url }}">← Back to Home</a>
  <span class="page-updated">
    Last updated: {{ page.last_updated }}
  </span>
</div>
