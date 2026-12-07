# F1 World Race

A racing game for iPhone that runs in the browser. Pick a 2026 Formula One car, a top-10 driver and your speed range, then race four computer drivers around the world: from the United States through Taiwan, China, Turkey, India, Mongolia, Russia, Germany, France, Portugal and Canada, and back to the starting line in the United States. The first car back wins.

## Play
Open `index.html` in Safari on an iPhone. It is one self-contained file. For full screen, tap Share → Add to Home Screen.

## Controls
- **Start lights**: wait for green. Pressing GO early is a jump start and costs a 2-second penalty.
- **GO button**: tap it again and again. The faster you tap, the faster you go.
- **Steering wheel**: drag it in a circle with one thumb.
- **Gears ▲ / ▼**: shift up when the rev bar turns red. Too high a gear at low speed bogs the engine. You can turn on automatic gears in setup.
- Driving right behind another car gives you a slipstream boost. Leaving the road slows you, and so does hitting cars or scenery.
- Keyboard, for desktop testing: arrows to steer, Space for GO, Q/E for gears, Esc to pause.

## Editing
The cars (`TEAMS`), drivers (`DRIVERS`) and countries (`ROUTE`) are plain arrays at the top of the script in `index.html`.
