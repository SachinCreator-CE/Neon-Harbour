## Neon Harbor

An open-world driving and action game that runs in the browser. It is set on a harbor island at sunset. There is nothing to install: it is a single `index.html` built on three.js r147, which loads from a CDN.

You can take any car or bike on the street, fight or pick up a gun, run story missions, and outrun the harbor police and their helicopter.

## Play

- **Online:** [sachinbalakrishna.cv/neon-harbour](https://sachinbalakrishna.cv/neon-harbour/)
- **Locally:** open `index.html` in a recent browser. Chrome, Edge or Firefox are best on a computer, and it also runs in phone browsers.
- **Vercel:** import this repo as a new project. Use the "Other" framework preset with no build command and no output directory. It deploys as a static site.
- **GitHub Pages:** go to Settings → Pages, choose "Deploy from a branch" and pick `main` / root.

## Controls.  

| Key | Action |
| --- | --- |
| W A S D | Drive / walk |
| Mouse | Look around |
| J / click | Punch / shoot |
| Right mouse | Aim |
| Tab (hold) | Weapon wheel |
| 1 – 5 | Pick weapon |
| Q | Next weapon · radio in car |
| R | Reload |
| Space | Handbrake · drift / jump |
| Shift | Sprint |
| F | Get in / out · bail out at speed |
| V | Change camera |
| C | Look back |
| H | Horn |
| M | Sound on / off |
| Esc | Menu · sensitivity |

Gamepads work too.

### On a phone

The game plays held upright or sideways.

- **Moving:** put your thumb anywhere on the left side and a stick appears under it. Push it to the edge to run. In a car it becomes a left–right steering slider.
- **On foot:** the right side has Punch (it becomes Shoot when you hold a gun), Jump and Switch weapon. A **Get in** button appears when a car or bike is close.
- **Driving:** the right side has Gas, Brake, Drift and Get out. Horn and Radio sit next to Menu and Camera at the top left.
- **Looking around:** drag anywhere else on the screen.

## What's in it

- **City:** an island city with traffic lights, lanes and intersections, a promenade, a pier, a lighthouse and street props you can knock over.
- **Time and weather:** a full day/night cycle plus rain and overcast weather.
- **Rendering:** HDR rendering with SSAO, screen-space reflections, god rays and live reflection probes.
- **Vehicles:**
  - Cars and bikes with suspension, drifting, damage and dents.
  - Doors that open, tyres that can pop, and breakable lights and glass.
- **Traffic and people:**
  - AI traffic that stops at red lights.
  - Street racers in neon-lit cars that drift through town, usually with police chasing them. Steal one and the chase is on you.
  - Pedestrians cross at crossings, chat in pairs, take phone calls, text while walking and dive out of the way of fast cars.
  - Ragdoll falls and get-ups, with no gore.
- **Police:**
  - A wanted system in which officers need line of sight, and the search centres on where you were last seen.
  - At higher wanted levels: roadblocks with stingers, PIT manoeuvres, shooting from cars, a helicopter and dispatch radio.
- **Missions:**
  - Four story missions, each with a cutscene and a medal at the end.
  - Side jobs and random street events: a bag thief and a security van.
- **Shops and progress:** shops for weapons and car resprays, with progress saved in the browser.

## Credits

All content is original. Rendering uses [three.js](https://threejs.org) (MIT).
