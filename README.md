# ASTROPEDIA

**Global Human Spaceflight & Astronaut Technical Archive**

ASTROPEDIA is an interactive web encyclopedia and technical database dedicated to the astronauts, cosmonauts, and taikonauts who have traveled into outer space. Built as a companion project to COSMOPEDIA, it combines deep-dive biographical and aerospace engineering monographs with a live animated orbital backdrop.

---

## Key Features

* **Comprehensive Spacefarer Catalog:** Browse and search through 650+ orbital and suborbital crew records across NASA, Roscosmos / USSR, ISRO, ESA, CNSA, and JAXA—plus instant dynamic record indexing for any spacefarer searched.
* **20-Chapter Technical Monographs:** Every astronaut dossier expands into an in-depth 20-chapter engineering and flight profile covering Astronaut Corps selection, Neutral Buoyancy Lab (NBL) spacewalk training, high-G centrifuge conditioning, spacecraft avionics, EVA spacesuit life support, microgravity physiology, and mission legacy.
* **Split-Screen Telemetry & Schematics:** Inspecting any astronaut pins their mission profile alongside interactive SVG schematics of the **Extravehicular Mobility Unit (EMU) Portable Life Support System (PLSS)** and **Biomedical UHF Telemetry Circuit**.
* **Interactive Orbital Backdrop:** Features a custom HTML5 Canvas animation with twinkling stars, slowly drifting orbital spacecraft (the International Space Station, multi-stage rockets, and tumbling space debris), and an astronaut standing directly atop the search bar.

---

## Live Deployment

Once GitHub Pages is enabled (pointing to the `main` branch `/docs` folder or root), the live application is accessible at:
`https://damu7341.github.io/ASTROPEDIA.APP/`

---

## Repository Structure

```text
ASTROPEDIA.APP/
├── docs/
│   └── index.html      # Complete standalone application (UI, styles, canvas animation & archive engine)
├── LICENSE             # MIT License
└── README.md           # Project documentation
