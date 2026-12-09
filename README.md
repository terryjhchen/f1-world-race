# F1 World Race

A racing game for iPhone that runs in the browser. Pick a 2026 Formula One car and a steering wheel colour, a top-10 driver and your speed range, then race four computer drivers around the world. The route starts in the United States and runs through 20 countries: Taiwan, China, Turkey, India, Mongolia, Russia, Finland, Sweden, Norway, Germany, Ukraine, Greece, Italy, France, Spain, Portugal, Argentina, Peru, Colombia and Canada. It ends back at the starting line in the United States. The first car back wins.

Steering wheel colours: rainbow, brown, wooden, gold, silver, red, orange, green, yellow, blue.

## Play
Open `index.html` in Safari on an iPhone. It is one self-contained file. For full screen, tap Share → Add to Home Screen.

## Controls
- **Start lights**: wait for green. Pressing GO early is a jump start and costs a 2-second penalty.
- **GO button**: tap it again and again. The faster you tap, the faster you go.
- **Steering wheel**: drag it in a circle with one thumb.
- **Gears ▲ / ▼**: shift up when the rev bar turns red. Too high a gear at low speed bogs the engine. You can turn on automatic gears in setup.
- **Auto-drive** (turn it on in setup): the car speeds up and slows down by itself, easing off for corners and slower cars. You still steer with the wheel.
- Driving right behind another car gives you a slipstream boost. Leaving the road slows you, and so does hitting cars or scenery.
- Keyboard, for desktop testing: arrows to steer, Space for GO, Q/E for gears, Esc to pause.

## Editing
The cars (`TEAMS`), drivers (`DRIVERS`) and countries (`ROUTE`) are plain arrays at the top of the script in `index.html`.
