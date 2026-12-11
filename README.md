<div align="center">

<a href="https://samadel98.github.io/TurboFAN/">
  <img src="preview.png" alt="Cutaway 3D model of an airliner turbofan engine with glowing airflow, titled Inside the Turbofan" width="100%">
</a>

# Inside the Turbofan

**A cut-open airliner jet engine you can run in your browser.**<br>
Push the thrust lever, climb to cruise, and follow the air through the fan, compressors, combustor and turbines.

<a href="https://samadel98.github.io/TurboFAN/"><img alt="Open the live demo" src="https://img.shields.io/badge/Open%20the%20live%20demo-%E2%86%92-d95926?style=for-the-badge&labelColor=0a0f12"></a>

<img alt="three.js r183" src="https://img.shields.io/badge/three.js-r183-0a0f12?style=flat-square&logo=threedotjs&logoColor=white">
<img alt="WebGL 2" src="https://img.shields.io/badge/WebGL-2-0a0f12?style=flat-square&logo=webgl&logoColor=white">
<img alt="Plain JavaScript, no framework" src="https://img.shields.io/badge/JavaScript-no%20framework-3987e5?style=flat-square&logo=javascript&logoColor=white">
<img alt="One HTML file" src="https://img.shields.io/badge/one%20HTML%20file-nothing%20to%20install-199e70?style=flat-square">
<img alt="MIT license" src="https://img.shields.io/badge/license-MIT-9085e9?style=flat-square">

[What you can do](#what-you-can-do) · [The tour](#the-tour) · [Controls](#controls) · [How the numbers are made](#how-the-numbers-are-made) · [Run it locally](#run-it-locally)

</div>

<br>

Most explanations of a jet engine are a diagram with arrows. This one is the engine itself: a 3D model of a LEAP-1A-class turbofan (the engine on the Airbus A320neo), cut open and running. Every number on screen comes from a small thermodynamic model, so when you move the lever the fan spins up, the exhaust gets hotter, the gauges climb and the chart in the lesson redraws.

<p align="center">
  <img src="docs/cockpit.webp" alt="The full page on a desktop screen: the engine in cutaway view with labelled parts and airflow particles, an engine display with N1 and EGT dials, the guided tour open on the Overview chapter, and the thrust lever and flight controls" width="100%">
</p>

## What you can do

- **Fly the engine.** The thrust lever has the real detents (TOGA, FLX/MCT, CL, IDLE, reverse idle and max reverse). Altitude goes from the runway to 41,000 ft and speed up to Mach 0.85, with one-click Ground, Take-off, Climb and Cruise presets.
- **Start it and shut it down.** Flip ENG MASTER and watch the start sequence: starter, igniters at about 22 % N2, light-off, starter cut-out at 50 %.
- **Look inside.** Switch between the whole engine, a cutaway and an exploded view. Turn it, zoom in, and toggle the airflow particles and part labels.
- **Read the instruments.** N1, N2, EGT and fuel flow on an Airbus-style engine display, with thrust, airflow and bypass ratio along the top.
- **Take the tour.** Nine short chapters, each with one live chart, then a six-question quiz.
- **Slow it down.** Slow motion makes the start-up and the spools easy to follow. If your system asks for reduced motion, the page starts slowed down.

It also follows your system's light or dark theme, and every chart has a **Table** button that shows the same numbers as text.

## The tour

The chapters follow the air from the intake to the exhaust, using the old mechanic's shorthand: *suck, squeeze, bang, blow*. Press <kbd>0</kbd>–<kbd>9</kbd> to jump straight to one.

| # | Chapter | What it explains | Live figure |
|:-:|---|---|---|
| 0 | **Overview** | Push air backwards, get pushed forwards | Where the thrust comes from: fan air vs core air |
| 1 | **Suck** | A propeller in a duct does most of the work | How fast the fan tips meet the air |
| 2 | **Squeeze** | Thirteen small pushes add up to 40 atmospheres | Pressure after each compressor stage |
| 3 | **Bang** | A flame that never goes out | Temperature of the air through the engine |
| 4 | **Blow** | The turbines keep everything turning | What the turbines drive, and how fast the jets leave |
| 5 | **Cycle** | Suck, squeeze, bang, blow on one chart | The Brayton cycle on a temperature–entropy chart |
| 6 | **Bypass** | Move more air, more slowly | A bigger fan around the same core, from turbojet to UltraFan |
| 7 | **Spools** | Two engines, one inside the other | The two shafts, their speeds, and the start sequence |
| 8 | **Reverse** | Turning the fan's air around | How the cascade thrust reverser works |
| 9 | **Quiz** | Six questions about the turbofan | Each answer links back to the chapter that explains it |

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/chapter-squeeze.webp" alt="Squeeze chapter: bar chart of pressure after each stage, from the fan through the booster to the tenth HP compressor stage at 42 bar">
      <p align="center"><sub><b>Squeeze.</b> Point at a stage to light it up on the model.</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/chapter-cycle.webp" alt="Cycle chapter: temperature–entropy chart of the live Brayton cycle with numbered engine stations">
      <p align="center"><sub><b>Cycle.</b> The Brayton loop redraws as you move the lever.</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/chapter-bypass.webp" alt="Bypass chapter: a bypass-ratio slider with presets from turbojet to UltraFan, and charts of fuel burn and propulsive efficiency">
      <p align="center"><sub><b>Bypass.</b> Drag the slider and the 3D fan grows with it.</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/chapter-spools.webp" alt="Spools chapter: diagram of the low-pressure spool in green and the high-pressure spool in violet, with their speeds and a button to shut the engine down">
      <p align="center"><sub><b>Spools.</b> Green turns at N1, violet at N2.</sub></p>
    </td>
  </tr>
</table>

## Controls

<img src="docs/mobile.webp" alt="The page on a phone: the engine model on top with four labelled parts and the view switches under it, then the chapter tabs and the Overview text, with a bar along the bottom showing N1, EGT and thrust above the REV, IDLE, CL, FLX and TOGA lever buttons" width="240" align="right">

| Mouse or touch | Does |
|---|---|
| Drag (swipe sideways on a phone) | Turn the engine |
| Scroll / pinch | Zoom |
| Right-drag | Pan |

| Key | Does |
|---|---|
| <kbd>↑</kbd> <kbd>↓</kbd> | Move the thrust lever |
| <kbd>Page Up</kbd> <kbd>Page Down</kbd> | Jump to the next detent (with the lever focused) |
| <kbd>0</kbd>–<kbd>9</kbd> | Go to a chapter |
| <kbd>V</kbd> | Whole, cutaway, exploded |
| <kbd>F</kbd> / <kbd>L</kbd> | Airflow / labels on or off |
| <kbd>M</kbd> | Start or shut down the engine |

On a phone the page stacks: the model first, then the tour, then the lever and flight controls, then the engine display. A bar along the bottom keeps the lever positions and the N1, EGT and thrust readouts in reach while you read, and steps aside once the full controls scroll into view.

<br clear="right">

## How the numbers are made

The engine runs on a simplified cycle model written for this page:

- **Atmosphere.** The International Standard Atmosphere gives the outside temperature and pressure at any altitude.
- **Cycle.** A two-stream turbofan with separate fan and core exhausts. The fan, a 3-stage booster and a 10-stage high-pressure compressor squeeze the core air to an overall pressure ratio of about 40. The combustor burns Jet A-1, and the turbines and nozzles expand the gas back down. About 14 % of the core air bypasses the burner to cool the turbine.
- **Calibration.** 100 % N1 is 3,856 rpm and 100 % N2 is 16,645 rpm, the take-off EGT limit is 1,060 °C (all from the EASA type certificate data sheet E.110 for the LEAP-1A), and the bypass ratio is 11 : 1.
- **Dynamics.** The spools have inertia, so N1, N2 and EGT lag behind the lever the way they do on a real engine. Start-up and shut-down are simulated step by step.

> [!NOTE]
> The numbers follow the right trends and land in the right range, but they are not manufacturer data. This is a teaching model, not an engineering tool.

## Run it locally

The whole site is one file, [`index.html`](index.html), with its styles and scripts inlined. three.js and the fonts load from CDNs, so you need an internet connection.

```bash
git clone https://github.com/samadel98/TurboFAN.git
cd TurboFAN
python -m http.server 8000
```

Then open <http://localhost:8000>. Double-clicking `index.html` works too.

**Requirements:** a browser with WebGL 2 (any recent Chrome, Edge, Firefox or Safari). Without WebGL 2 the 3D model is replaced by a message, and the chapters, instruments and charts still work.

## Built with

- [three.js](https://threejs.org/) r183 for the 3D engine, with custom GLSL shaders for the airflow, flame and exhaust plume
- Plain JavaScript modules and hand-drawn SVG for the gauges and charts, no framework
- [Archivo](https://fonts.google.com/specimen/Archivo) for text and [B612 Mono](https://fonts.google.com/specimen/B612+Mono), a typeface first designed for Airbus cockpit displays, for the instruments
- GitHub Pages for hosting

## License

[MIT](LICENSE) © 2026 Abdessamad El Adel
