# Roblox Length Converter

**[Open the live Roblox Length Converter](https://xad0.github.io/Roblox-length-converter/)**

A responsive, dependency-free browser tool for converting Roblox studs to metric and imperial length units — and back again.

## Features
- Convert between studs, Plane Crazy blocks (PC blocks), metres, centimetres, kilometres, feet, and inches.
- Choose any unit as the input and any unit as the output.
- See all equivalent values update live.
- Swap units, reset values, and copy results.

## Conversion basis
`1 stud = 11.02 inches = 0.279908 metres`  
`1 PC block = 2.5 studs = 0.69977 metres`

The converter uses the stated Roblox stud conversion factor of `0.279908 m` per stud and the Plane Crazy block factor of `2.5 studs` per PC block. Metric and imperial units use standard definitions.

## Run locally
Open `index.html` in any modern browser. No build step, framework, dependencies, backend, or API keys are required.

## GitHub Pages deployment
The live site is hosted with GitHub Pages from the `main` branch and repository root (`/(root)`). To configure it:

1. Open [Settings → Pages](https://github.com/xad0/Roblox-length-converter/settings/pages).
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Set the branch to **main** and the folder to **/(root)**.
4. Click **Save** and wait for GitHub Pages to publish the site.

The website is static and runs entirely in your browser.