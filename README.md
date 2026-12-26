# AtapSejuk

**Check the cooling before you buy.**

A browser tool that helps households without air conditioning compare affordable roof upgrades within their budget.

- **Challenge:** Future Materials Innovation Challenge 2026
- **Track:** Sustainable Materials
- **Live demo:** [AtapSejuk](https://atap-sejuk-app.vercel.app/)
- **Video:** [Demo AtapSejuk](https://youtu.be/fNCGGUPluVI)

## The problem
Sun-exposed roofs, especially metal sheets, pass heat indoors. Households with limited money cannot easily tell which fix is worth buying.

## The solution
1. Pick a roof type: old metal, new metal or clay tile.
2. Set the city, roof area and budget.
3. See the estimated reduction in roof heat gain, the best options and a short action plan.

## Features
- 24-hour simulation using Open-Meteo forecast data, with built-in sample weather as a fallback
- Compares white paint, rice husk and coconut fibre insulation, and combinations
- Budget slider, top three options and a copyable plan with safety notes
- Editable prices and assumptions
- Comparison with a measured roof temperature
- English and Indonesian interface

## Scientific principle
For each hour, the roof surface temperature `Ts` is solved by bisection:

```
a*G = h(Ts - Ta) + e*sigma(Ts^4 - Tsky^4) + U(Ts - Ti)
```

| Symbol | Meaning |
|---|---|
| a, e | solar absorptance, thermal emissivity |
| G, Ta | sunlight (W/m2), air temperature |
| h | convection coefficient |
| U | heat transfer coefficient through the roof |
| Ti, Tsky | indoor and sky temperature (Kelvin in the equation) |

Insulation: `1/U_new = 1/U_old + thickness/k`. Daily heat gain is the sum of positive `U(Ts - Ti)` over 24 hours (Wh/m2).

## Values and sources
| Value | Used | Source |
|---|---|---|
| Absorptance, unpainted metal | 0.6 new, 0.7 old | [CoolCalifornia](https://coolcalifornia.arb.ca.gov/roof-product-comparison) |
| Absorptance, white paint | 0.4 (aged reflectance 0.6, since a = 1 - reflectance) | [Akbari and Menon, Lawrence Berkeley National Laboratory](https://digital.library.unt.edu/ark:/67531/metadc933566/m2/1/high_res_d/962706.pdf) |
| Emissivity, galvanized metal | 0.23 new, 0.88 old | [Engineering Toolbox](https://www.google.co.il/amp/s/www.engineeringtoolbox.com/amp/emissivity-coefficients-d_447.html) |
| Emissivity, white coating | 0.87 | [ENERGY STAR list (archive)](https://webarchive.library.unt.edu/eot2008/20081106014250/http:/www.energystar.gov/ia/products/prod_lists/roofs_prod_list.pdf) |
| k, rice husk / coconut fibre | 0.049 / 0.055 W/mK | [Yarbrough et al.](https://corpora.tika.apache.org/base/docs/govdocs1/063/063234.pdf) |

**Assumptions and simplifications:** see "References for former assumptions" below. Clay tile U, indoor temperature, wind speed and all prices remain assumptions.

## Example result
Old metal roof, 30 m2, Rp1,000,000 budget, **sample weather**: 5 cm rice husk, about Rp840,000, estimated **82% less heat gain through the roof**. This is a model output, not a measurement.

## Example prices (per m2, editable)
| White paint | Husk 3 cm | Husk 5 cm | Coconut 3 cm | Coconut 5 cm |
|---|---|---|---|---|
| Rp25,000 | Rp20,000 | Rp28,000 | Rp30,000 | Rp45,000 |

## Run locally
Open the folder in VS Code and start `index.html` with Live Server, or open the file in a browser. No API key or build step is needed. Internet is required for live weather, the chart library and fonts.

## Deploy
Push to GitHub, then **Settings > Pages > Deploy from a branch > main / root**.

## Project structure
```
index.html   app (HTML, CSS, JavaScript)
README.md    documentation
```

## Limitations
- Hourly steady-state model: no heat storage, and no room temperature prediction
- Not yet field validated
- Paint soils and ages
- Does not check roof structure or load

## Safety
Hire a roofer for work at height. Protect natural fibres from water, fire and pests. Do not brush, sand or drill asbestos roofing; call a specialist.

## Impact and feasibility
The tool explores low-cost materials, including agricultural by-products, and runs on a phone browser with no backend. Next steps: field tests, local price data and more materials.

## Credits
- Weather: [Open-Meteo](https://open-meteo.com)
- Charts: [Chart.js](https://www.chartjs.org) 4.4.1
- Font: Barlow (Google Fonts)
- Demo video narration: Kokoro text-to-speech; music synthesized with code
- Built with help from an AI assistant (Claude)

## Uncertainty range
Each recommendation shows a range, found by rerunning the model with all low/high combinations of: h (current value ±3), bare roof absorptance, white paint absorptance (0.3–0.5), emissivity (±0.05) and insulation k (husk 0.046–0.057, coconut 0.045–0.060). Some of these bounds are our own assumptions. It is a sensitivity range, not a statistical confidence interval, and does not cover weather or model structure errors.

## Roadmap
1. Controlled test: two identical metal sheets, one painted, measured side by side.
2. Temperature sensors (for example ESP32) on roofs before and after an upgrade.
3. A model with heat storage and indoor temperature.
4. Field trials in several homes, with local shop prices.

## References for former assumptions
| Model value | Reference | Note |
|---|---|---|
| U = 6, bare metal roof | ISO 6946 inside surface resistance 0.17 m2K/W for downward heat flow, so U = 1/0.17 = 5.9 ([table](https://yadda.icm.edu.pl/baztech/element/bwmeta1.element.baztech-2a5a03fb-2487-471d-940e-fe554999c46c/c/neugebauer_kitchen_1_2018.pdf)) | Neglects the thin metal sheet; surface to indoor |
| h = 12 | Wind correlation h = 5.7 + 3.8V ([ICME 2001 paper](https://me.buet.ac.bd/public/old/icme/icme2001/cdfiles/Papers/Thermal/02_final_te-07(7-12).pdf)) | Matches a light wind of about 1.7 m/s, which is assumed |
| Tsky = Ta - 8 K | Swinbank: Tsky = 0.0552 Ta^1.5 ([use in a roof study](https://arxiv.org/pdf/1312.1295)) | Simplification: Swinbank gives about 21 C at 32 C air, clear sky; the app uses 24 C |
| Clay tile emissivity 0.9 | [Miller, ORNL](https://web.ornl.gov/sci/buildings/conf-archive/2010%20B11%20papers/64_Miller.pdf) | Measured on a pigmented clay tile |

Still assumptions: clay tile U (4.5), indoor temperature (30 C, a chosen scenario), light wind speed and all prices.