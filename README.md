# Grow Log

iPhone-friendly seed-to-harvest grow tracker for indoor cannabis with **FoxFarm nutrients**, AC Infinity tent targets, training playbooks, and a plant journal.

Built in the same spirit as [Absinthe-007/GrowLog](https://github.com/Absinthe-007/GrowLog) and installable like Flavortown Finder: open in Safari → Share → **Add to Home Screen**.

## What it does

- **Today** — stage, day/week, this week’s FoxFarm mix (tsp + mL), and a to-do list
- **Week by week** — feed, training, tent targets, checks, and reference photos
- **Calendar** — milestones, waterings, projected dates
- **FoxFarm soil schedule** — Big Bloom, Grow Big, Tiger Bloom, Open Sesame, Beastie Bloomz, Cha Ching, Sledgehammer, with strength slider and batch calculator (Ocean Forest / Happy Frog hot-soil weeks, autoflower timeline squeeze)
- **Training** — photoperiod and autoflower LST / topping / defol playbooks
- **Tents & lights** — AC Infinity CLOUDLAB / IONFRAME presets, VPD / PPFD / RH targets
- **Controller presets** — pick Cannabis (photoperiod or autoflower) or Mushrooms for each tent and get stage-by-stage settings for the AC Infinity controller, inline fan, clip fans, CLOUDFORGE humidifier, HYDRONE dehumidifier, THERMOFORGE heater and a Della mini-split in the room. Cannabis tents can follow the plants' stage automatically; there's a Copy button to paste the settings anywhere
- **Healthy vs problems** — leaf patterns for deficiencies, burn, lockout, pests, mold, herms
- **Yield** — wet/dry weight, g/watt, g/sq ft
- **Strains** — auto-fill type, flower time, THC from the built-in library
- **Backup / cloud** — phone backup, optional sync to a private `GrowLog-data` GitHub repo

Data stays on the device unless you turn on cloud sync.

## Run locally

```bash
python3 -m http.server 3847 --bind 127.0.0.1
```

Open `http://127.0.0.1:3847` in a browser. On iPhone, use Safari and **Add to Home Screen** so it opens full-screen with the Grow Log icon.

## Files

| File | Purpose |
|---|---|
| `index.html` | Shell, styles, PWA meta |
| `app.js` | App logic |
| `content.js` | FoxFarm chart, tips, photos, problems, gear presets |
| `strains.js` | Strain database |
| `sw.js` | Offline cache |
| `icon-180.png` / `icon-192.png` / `icon-512.png` | Home-screen icons |

## FoxFarm notes (researched)

Official soil chart (tsp per gallon, feed up to twice weekly, pH 5.6–6.8):

- Weeks 1–4 veg @ 18/6 light; weeks 5–12 flower @ 12/12
- Big Bloom runs the whole grow; Grow Big is the veg nitrogen driver; Tiger Bloom starts flower week 1 (chart week 5)
- Extend veg by repeating week 4; extend flower by repeating week 12
- Full chart runs hot — many growers start near **50%** strength
- Ocean Forest: plain water ~first 3 weeks; Happy Frog ~2 weeks
- Never mix concentrates; water first, then each bottle one at a time

Sources: [FoxFarm feeding schedules](https://foxfarm.com/feeding-schedules), [official soil PDF](https://foxfarm.com/download/13115/), grower charts on THCFarmer / Matt’s Hydroponics.

*FoxFarm labels its charts as recommendations only. Watch the plant. Grow laws vary — know the rules where you live.*
