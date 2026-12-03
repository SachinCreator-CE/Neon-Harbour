# Neon Harbor

An open-world driving and action game that runs in the browser. It is set on a harbor island at sunset. There is nothing to install: it is a single `index.html` built on three.js r147, which loads from a CDN.

You can take any car or bike on the street, fight or pick up a gun, run story missions, and outrun the harbor police and their helicopter.

## Play

- **Locally:** open `index.html` in a recent desktop browser. Chrome, Edge or Firefox are best.
- **Vercel:** import this repo as a new project. Use the "Other" framework preset with no build command and no output directory. It deploys as a static site.
- **GitHub Pages:** go to Settings → Pages, choose "Deploy from a branch" and pick `main` / root.

## Controls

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

Gamepads work too. On a phone, a left stick drives or walks, and buttons on the right cover gas, brake, running, fighting, switching weapons and getting in.

## What's in it

- **City:** an island city with traffic lights, lanes and intersections, a promenade, a pier, a lighthouse and street props you can knock over.
- **Time and weather:** a full day/night cycle plus rain and overcast weather.
- **Rendering:** HDR rendering with SSAO, screen-space reflections, god rays and live reflection probes.
- **Vehicles:**
  - Cars and bikes with suspension, drifting, damage and dents.
  - Doors that open, tyres that can pop, and breakable lights and glass.
- **Traffic and people:**
  - AI traffic that stops at red lights.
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
