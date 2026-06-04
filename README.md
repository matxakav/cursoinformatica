# SimHub — Interactive Simulation Suite

A self-contained, browser-based collection of two linked simulators built with plain HTML, Tailwind CSS, and vanilla JavaScript. No build step or server required — open `index.html` directly in a browser.

---

## Files

| File | Description |
|------|-------------|
| `index.html` | **Cybersecurity Simulator Hub** — main entry point |
| `aguasim.html` | **AQUA-DECAY** — Water Quality Decay Simulator |

---

## Cybersecurity Simulator Hub (`index.html`)

A tabbed dashboard with four interactive security modules and a link to the AQUA-DECAY simulator.

### Modules

**1. Diffie-Hellman Key Exchange**
Visual colour-mixing analogy alongside live DH mathematics (p = 23, g = 5). Private keys are derived from the colour pickers and public values are computed in real-time. Includes an animated wire-exchange, an Eve eavesdropper panel showing what an attacker intercepts, a brute-force demo illustrating the Discrete Logarithm Problem, and a step-by-step explanation of why large primes make DH unbreakable.

**2. Spot the Phish**
A simulated phishing email with interactive red flags — hover to reveal the malicious link destination, click to see the consequence, or report correctly to pass. Highlights spoofed sender domains and suspicious URLs.

**3. SQL Injection Playground**
Live backend query visualiser that highlights SQL syntax as you type. Demonstrates `OR`-based authentication bypass, comment injection (`--`), and syntax errors. Includes a scrollable DB engine console showing query execution logs.

**4. Defense in Depth**
Canvas-based animation of a layered security model. Toggle Firewall, Auth/MFA, and Encryption rings on and off and watch malicious (red) vs. benign (green) traffic particles interact with each layer before reaching the data core.

---

## AQUA-DECAY Simulator (`aguasim.html`)

A 7-day chlorine decay model for a water distribution network, based on first-order bulk and wall reaction kinetics (EPANET-style equations).

### Features

- **Network map** — 5 nodes (source, junctions, elevated tank, residential zone) connected by 5 pipes with animated water-quality particles coloured by chlorine concentration.
- **Parameter sliders** — source chlorine C₀, bulk decay k_b, wall decay k_w, and network demand factor, all with live recalculation.
- **7-day timeline scrubber** — scroll through the full simulation history; click any node or pipe to inspect its chlorine level, water age, and flow data.
- **Trend chart** — 7-day concentration curve for the selected element with a danger-zone threshold line.
- **Diurnal demand pattern** — realistic 24-hour demand profile driving hydraulic flow balance and water-age accumulation.

---

## Usage

1. Open `index.html` in any modern browser.
2. Use the sidebar to navigate between security modules.
3. Click **Launch Main Simulator** on the dashboard to open the AQUA-DECAY simulator in a new tab.
