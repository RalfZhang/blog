---
title: "InkCity Retrospective: A Wallpaper That Draws a New City Every Day, and the Pitfalls Behind It"
description: InkCity turns a different city's OpenStreetMap streets into your wallpaper every day. A retrospective on building it with Tauri and Rust, pitfalls included.
date: 2026-10-07T16:16:13-07:00
tags:
- Tauri
- Rust
- OpenStreetMap
- AI
keywords:
- InkCity
- desktop wallpaper
- city map wallpaper
- cross-platform desktop app
- macOS
- Windows
- Linux
- Overpass API
- TypeScript
- release-please
- Claude Code
- retrospective
slug: ink-city-app
---

At the end of May this year I started building a small desktop app called InkCity. Every day at midnight it picks one of more than a thousand cities, draws that city's OpenStreetMap road network as an "ink on paper" style map, and sets it as your desktop wallpaper. It runs on macOS, Windows and Linux.

GitHub: https://github.com/RalfZhang/ink-city

![InkCity's settings window](settings.png)

For example, just after midnight on October 6, InkCity left these three lines in the log on my computer (the log uses UTC; in local time that's just past midnight):

```text
[07:00:09] [pipeline] scheduled city for 2026-10-06: Santa Cruz de la Sierra (BO)
[07:00:09] [renderer] drew 355 water, 31410 roads, 6 railways, 62 airports at 3420x2224
[07:00:11] [pipeline] wallpaper set: Santa Cruz de la Sierra (BO)
```

That is, within two seconds it got the day's city (Santa Cruz de la Sierra in Bolivia), drew its 30,000-plus roads, water and airport runways into a screen-sized image, and set it as the wallpaper:

![Wallpaper for October 6, 2026: Santa Cruz de la Sierra, Bolivia](santa-cruz.webp)

*The wallpaper for October 6. Santa Cruz's old town sits inside ring road after ring road; on the left is the Piraí River. Map data © OpenStreetMap contributors.*

The feature fits in one sentence, but from the first commit on May 28 to v0.12.2 on September 7, I shipped 30 versions in total, and it was a good deal harder than I expected. This post is a short record of how it was built, and the pitfalls I ran into along the way.

## Tech Stack

Before writing any code, I wrote a `task.md`, and the stack was settled right there:

- Tauri 2 (Rust + React/TypeScript)
- Maps drawn on a Canvas in a hidden WebView and exported as PNG
- Data from OpenStreetMap's Overpass API
- Visual style based on [city-roads](https://github.com/anvaka/city-roads)

Why Tauri? It's a very small project and I wanted to ship it soon, so when picking a framework I mainly looked at these points:

1. One codebase for three platforms. Building each platform separately takes too much time, and there's a lot to learn (Swift, C# and GTK: three sets of APIs).
2. A small installer, with just enough features.
3. Being able to use the React + TypeScript I already know.
4. Ideally, learning something new along the way.

By these points, native development fails point 1. Qt means writing C++ / QML, which fails point 3, and the learning curve is fairly steep. Electron ships its own Chromium and Node.js, so the installer is too big. Tauri uses the WebView that comes with the system, has official plugins for the tray, launch at login and auto-update, and only needs a little Rust on the backend, which happens to cover point 4 as well.

After using it for a while, I think it was the right pick. The macOS and Windows builds come from the same code, and when I added Linux support in September, the new platform code was mainly two files: setting the wallpaper (389 lines) and detecting the tray (117 lines). The settings UI and the map renderer are both written in TypeScript, so my front-end experience carried straight over.

The installers are 33 MB on Windows and 68 MB on macOS (universal). To be honest, that's not small, but most of it is the Bun sidecar I'll talk about later: it takes 132 MB of the macOS app bundle, while the Tauri app itself is only 43 MB (both architectures together).

There are some problems, of course. The three platforms use different WebView engines (WKWebView, WebView2, WebKitGTK), so each one has to be tested separately. Tauri's bundler has bugs too, and "Five Versions in One Day" below is one example.

## The First Version

The first version only did the simplest possible flow: pick today's city → fetch the OSM data → render a PNG → set it as the wallpaper.

The cities were GeoNames' 1,000 most populous, and the date determined the index:

```text
index = (days_since_2023-03-03 × 379) % N
```

Here 379 is prime and coprime to N, so the mapping is a permutation: it looks random, but no city repeats within N days.

The first commit went in during the early hours of May 28, and v0.2.0 shipped that same evening.

Over the following three months the flow itself didn't change, but every step was reimplemented. Below I'll go through them one by one.

## Picking Cities

A week into the population list, I noticed a problem: it was full of cities with big populations that most people have never heard of. The fun of this wallpaper is wondering "where is this today?", and if most days bring a city you've never heard of, it's not much fun.

Looking closer, the list had two more problems:

1. Clustering. China and India together made up more than a third of it.
2. Duplicates. Districts and satellite cities had their own entries, such as Pudong and Minhang in Shanghai, or Brooklyn and Queens in New York. The wallpaper is only 20 km wide, so these come out as almost the same picture.

So I put together two new city lists:

- `cities-famous.json` (992 cities): sorted by "fame". Fame is the number of Wikidata sitelinks (that is, how many language editions of Wikipedia have an article on the city) times the log of the population.
- `cities-countries.json` (284 cities): the capital and the largest city of every inhabited country and territory (ISO 3166-1). For tiny countries like Nauru, where the two points sit next to each other, only one is kept.

The fame list alone leans toward Europe and North America, with the US by itself at 11.8%, so I added the second list, which brought coverage from 197 countries and territories up to 243. Merged and deduplicated by id, the two lists come to about 1,055 cities, and that's the current pool. Here's the comparison:

| | Population top 1000 | Fame top 992 | Capitals + largest cities | Current pool |
|---|---|---|---|---|
| Cities | 1000 | 992 | 284 | 1055 |
| Countries and territories covered | 132 | 197 | 243 | 243 |
| Most represented country | China 26.5% | US 11.8% | 1–2 per country | US 11.1% |
| China + India share | 35.7% | 8.7% | 1.4% | 8.2% |
| Within 20 km of a larger city | 148 | 48 | 9 | 55 |

In the settings window, there's a line of local text under the city name. The rule is to use the local language first, and fall back to English when there isn't one. The rules for it got more and more detailed over time: Lhasa is written in Tibetan as ལྷ་ས་, Hohhot in vertical Mongolian script as ᠬᠥᠬᠡᠬᠣᠲᠠ, Montréal in Québec keeps its French spelling, and each Indian state uses its own official language.

### Coordinates

A city's coordinate decides the download area, the crop center and the projection origin all at once. The long edge of the picture is only 20 km, so if the coordinate is a few kilometers off, the city ends up in a corner.

GeoNames and Wikidata often give the geometric center of an administrative area. When I compared the two, Dubai was 21 km off. Tokyo was even worse: the center of Tokyo Metropolis lands about 980 km away in the Pacific (because the metropolis also governs the Ogasawara Islands, far to the south).

Later I switched to OSM's `place` nodes, the point mappers put at the city center, which openstreetmap.org also uses to label the city. But that point isn't always a good fit either, and you still have to draw it to see. For example, Hangzhou's node is in Qianjiang New City, which leaves only one edge of West Lake in the picture, so Hangzhou kept its old coordinate centered on West Lake.

### The Schedule

The advantage of the `(days × 379) % N` formula is that it's stateless: any machine can work out which city a given day gets. But you can't pin a city to a day, and once the pool changes, every day changes with it. A pseudo-random generator seeded with the date has the same problems, and it can't even guarantee "no repeat of the same city within 30 days".

So now the schedule is stored instead. Each GitHub Actions run draws a city only for "today + 6", and writes it to the schedule, `city-list.json`, on the `data` branch. A day that already has a city is never redrawn. The draw has two limits: the same city can't repeat within 30 days, and the same country can't repeat within 5 days. To pin a city to a day, just edit the JSON.

The client no longer computes the city either. It only reads the schedule, and on a day it can't get the schedule, it doesn't change the wallpaper.

## Map Data

OSM data is queried through the Overpass API. A single union query returns the roads, water, airports, railways and aerial lifts within a 20 km square.

But Overpass is a free public service. It's fairly slow, it rate-limits (429 / 504), it rejects requests without a User-Agent with a 406, and it's often unreachable from mainland China. Having every user's computer query it at midnight would be unreliable, and it would also put a burden on a public service.

So I set up precaching on the first day: every 6 hours, GitHub Actions fetches the data for the next few days, trims it down, and pushes it to the repo's `data` branch, which jsDelivr then serves as a CDN. Only the latest data is needed, so each run rebuilds the `data` branch as a single orphan commit and force-pushes it.

Here's the full data flow today:

![Data flow: Overpass API → GitHub Actions precaching every 6 hours → data branch + CDN → desktop app (local cache → CDN → live fetch); a future website reads the same CDN data](arch-dataflow-en.svg)

Two details here:

- jsDelivr caps single files at 20 MB, and one day of Toronto is 28.8 MB, so every file also ships as a `.gz`. (This isn't to save bandwidth. It's so the CDN will serve the file at all.)
- There's more than one CDN, too: after jsDelivr's several hostnames come statically and githack. GitHub raw has the lowest priority, because it's often DNS-poisoned in mainland China.

### Data Format

Users don't always upgrade, so old and new clients will coexist for a long time, while there's only one copy of the data on the CDN. To stay compatible, I set a rule: `elements` only ever holds roads, in the same format as the first version. Each new layer goes into a new top-level field, and `v` marks the version.

```json
{
  "v": 6,
  "elements":   [{ "type": "way", "tags": { "highway": "primary" }, "geometry": [...] }],
  "water":      [...],
  "airports":   [...],
  "railways":   [...],
  "aerialways": [...],
  "date": "2026-10-06",
  "city": { "name": "Santa Cruz de la Sierra", "country": "BO", "lat": -17.78, "lon": -63.18 }
}
```

This way, old clients ignore fields they don't recognize, and new clients treat a missing layer as switched off. If I had put water into `elements`, old clients would have drawn lakeshores as roads.

Note: always bump the version when adding a layer. CI skips cities it has already cached, and only refetches when the version changes. If you add a field without bumping the version, the cached cities never get the new layer, and it takes days to show up.

### Fallback Data

The data actually has two sources: the CI precache, and a live fetch from Overpass by the client when every CDN fails. At first these were two separate pieces of code. CI used TypeScript, and the client had a small Rust implementation with a "keep in sync" comment.

Then water shipped, and they were no longer in sync. Turning coastlines into sea needs the JS library `polygon-clipping`, which the Rust version didn't implement, so whenever the CDN missed, the fallback data was missing a whole layer of water.

So I just deleted the Rust version and used `bun build --compile` to compile the TS fetch script into an executable, shipped in the installer as a Tauri sidecar. Rust starts it as a subprocess when needed. Now the fallback data is exactly the same as what's on the CDN.

But this adds a 60-plus MB binary with its own runtime to the installer, and it's also why the Linux AppImage can't be built (more on that in the Linux section).

## Drawing

The canvas matches the screen's physical pixels, the crop matches the screen's aspect ratio, and coordinates map linearly onto the canvas, so nothing needs to be stretched. The hard part is what to draw, and how to make it look good.

Let me start with why the drawing happens on the client. I did consider rendering PNGs in CI so the client only downloads them. But aspect ratios, light and dark themes, custom colors, three line weights, plus all kinds of experimental toggles, add up to more combinations than you could ever enumerate. A single 3420×2224 PNG is also 2–5 MB, while the compressed map JSON is only a few MB. Native drawing in Rust might be faster, but it would mean writing a second renderer that the future website couldn't use. Canvas in the WebView is already fast enough: the 30,000-road map at the top took two seconds from data to wallpaper, and the code can be reused.

To be reused, the rendering code has to be platform-independent. `src/core/` depends only on the standard Canvas 2D API, not on Tauri, React or Node, and its entry point is a single function:

```ts
export function drawScene(ctx: CanvasRenderingContext2D, req: DrawReq): SceneCounts
```

The desktop app calls it inside the hidden WebView, and my local batch-render script calls it through node-canvas. A future website could use the folder directly too: read the same day's data from the same CDN, and draw exactly the same picture in the browser. The heavy jobs, like fetching data and stitching coastlines together, live in `src/core/osm/` and only run in CI and the sidecar:

![One src/core in three places: CI runs it directly with tsx, the desktop app uses it through the Bun sidecar and the hidden WebView, and a future website will too; osm/ fetches the data, render draws it](arch-core-en.svg)

### Water

I built water twice.

The first try was in late May. I drew the boundaries between land and water, that is, coastlines, riverbanks and lakeshores. These lines got mixed up with the roads until you couldn't tell them apart, and a single river could sprout several lines, so I had to set it aside.

Back then, my request to Claude Code was a single sentence: "let's add the boundaries between water and land to the map". Two weeks later, on the second try, I wrote the requirements down before starting. An excerpt (translated from Chinese):

> 1. Fill whole bodies of water only; no outlines.
> 2. To avoid all sorts of bugs, I think we should copy openstreetmap's water coloring as closely as we can. Note: base colors only, no special textures (marshes and the like).
> 3. If the JSON data needs to change, keep it compatible with users on the current version…
> 4. If you need temporary test data, save it under …/water_color_test/ … and put light and dark renders sized for my screen in the same folder, with a timestamp suffix … so I can compare before and after.
> 5. Include test data for Macau, Xi'an, San Jose, Sydney, Kanayannur and Glasgow…

The first round of results showed the problems right away: the island Macau's Taipa sits on was painted as sea, and San Jose's Coyote Creek wasn't painted as a river. Along with these two bugs, I added Amsterdam, Qujing, Ipoh, Panama City and Nauru's Yaren as test cities.

The Taipa problem has to do with how OSM represents the sea. Let's look at how the sea is drawn from OSM data:

- OSM has no "sea" polygon, only coastlines (`natural=coastline`), with a convention: **land on the left, water on the right**;
- to draw the sea, you chain the coastlines that cross the picture, clip them to it, then walk clockwise along the edge to close off the areas with water on the right;
- islands are closed rings, cut out of the sea separately.

One corner of Taipa stuck out past the edge of the picture, so it was taken for mainland coastline crossing the picture, and the island's land got enclosed in the sea.

The fix is to start by treating every coastline that can be joined end to end into a ring as an island, whether or not it sticks out of the picture (the joining ignores direction, which also tolerates rings drawn the wrong way round). Only the open chains left over count as mainland coast. Then `polygon-clipping` merges all the sea and subtracts all the islands.

One more edge case: if there's no coastline in the picture at all, is it all land or all sea? The rule here is that if there isn't a single road either, it's sea.

![Wallpaper for October 1, 2026: Geneva](geneva.webp)

*Geneva on October 1 (dark theme). Lake Geneva is at the top, with the Rhône flowing west out of it; the parallel diagonal lines at top left are the airport's runway. Map data © OpenStreetMap contributors.*

### Runways

One day in early August the city was Ceuta, and its runway was drawn as a thick hollow ring.

I only understood why after drawing the runways of every cached city side by side: OSM maps runways in two ways, either as a centerline, or as a closed polygon outlining the whole runway. Ceuta's used the second way, but it was stroked as if it were a centerline, so it became a ring.

So when does a closed way count as an area? The AI gave me two rules, one after the other, and one of them was "only if it's tagged `area=yes`". I didn't take it. Instead I asked: "Could you look into how osm-carto implements this, and match it as closely as possible?"

After checking upstream, it turned out both rules were wrong. openstreetmap-carto (the default style on openstreetmap.org) settles this when the data is imported into the database: osm2pgsql treats `aeroway` as a polygon tag, so any closed aeroway is an area unless it's tagged `area=no`. And of the 23 cities I sampled, only 9 had `area=yes`.

Since then, for every drawing rule, I check what osm-carto does and cite it in a code comment (this rule also went into the AI's long-term memory). The railway styles, and what to leave out of them, were decided the same way later.

### Line Width

In September, while tuning line widths, I had the AI build a local test bench that re-renders 18 cities from real data in one batch. When I asked for 5000×5000 squares, the AI warned me that roads would come out 54% thicker than on the real wallpaper.

I asked it to explain using my computer and a 4K screen as examples, and the problem became clear. Line width was scaled by the canvas's pixel height (`height / 1000`), while the picture is always 20 km wide, and how many kilometers it covers vertically depends on the aspect ratio. Cancel out the height and you get:

**A road's width on the ground = line weight × the picture's height in km**

So resolution doesn't change the look, but aspect ratio does (this is a bit confusing; the table below makes it clearer):

| Aspect ratio | Frame height | Motorway width on the ground |
|---|---|---|
| 16:10 (2560×1664) | 13.0 km | 32.5 m |
| 16:9 (3840×2160) | 11.25 km | 28.1 m |
| 21:9 (3440×1440) | 8.37 km | 20.9 m |
| 32:9 (5120×1440) | 5.63 km | 14.1 m |

As you can see, on an ultrawide monitor the roads are only two-thirds as wide as on a laptop, and the whole map looks thin and faint.

My first reaction was to multiply by 1.2. The AI pointed out that this only makes everything thicker, and the dependence on aspect ratio would still be there. The right way is to tie line width to distance on the ground:

```ts
const METERS_PER_WEIGHT = 12;

function strokeScale(bbox: Bbox, height: number): number {
  const pxPerKm = height / groundHeightKm(bbox);
  return (METERS_PER_WEIGHT / 1000) * pxPerKm;
}
```

Picking 12 has another benefit: the weight table now reads as real road widths, for example a motorway at 2.5 × 12 = 30 m, a residential street at 8.4 m and a footway at 3.6 m. After the change I measured at every aspect ratio, and motorways came out at about 30 m each time.

## The Scheduler

The first scheduler was simple: work out how many seconds remain until the next midnight, sleep that long, then wake up and change the wallpaper.

```rust
let wait = secs_until_next_midnight();
tokio::time::sleep(Duration::from_secs(wait)).await;
```

But in testing, I found the wallpaper on my own computer wasn't updating by itself. So I listed the scenarios that had to work, and had the AI check them one by one:

1. The computer stays on past midnight;
2. It's shut down before midnight and turned on the next day;
3. It goes to sleep before midnight and wakes the next day;
4. The screen is locked across midnight and unlocked afterwards;
5. A user who follows the system's light or dark mode sees the system switch themes during the day.

The problem was number 3. `tokio::time::sleep` runs on a monotonic clock, and the monotonic clock barely moves while the machine sleeps. Close the lid for a whole night, and to the scheduler only a few minutes may have passed. It's still waiting for that "midnight".

So I stopped "sleeping until a certain moment" altogether, and switched to reconciling every 60 seconds:

```rust
async fn reconcile(app: &AppHandle) {
    let Some(desired) = pipeline::desired_signature(app) else {
        return; // updates disabled, or Customized with no pin
    };
    let up_to_date =
        app.state::<AppState>().last_applied.lock().unwrap().as_deref() == Some(desired.as_str());
    if up_to_date {
        return;
    }
    if let Err(e) = pipeline::run_now(app.clone()).await {
        log::error!("[scheduler] pipeline failed: {}", e);
    }
}
```

The code is simple, so I won't explain it further. The idea is to describe the desired state with a string, `daily:<local date>:<light|dark>`, compare it with the state that's already set, and redraw if they differ.

This costs almost nothing most of the time, and crossing midnight, waking, unlocking, booting, changing time zones or switching themes are all caught within a minute. That's how the wallpaper in the opening log was in place right after midnight.

## Linux Support

Linux support (deb and rpm) arrived in early September. A lot of things I never had to worry about on macOS and Windows, I have to handle myself on Linux. There were four main problems:

1. There's no single API for setting the wallpaper;
2. The tray may not exist;
3. Wayland has no "primary monitor";
4. There are no in-app updates.

Problem 1 can only be handled per desktop, based on `XDG_CURRENT_DESKTOP`: `gsettings` on GNOME, D-Bus calls into the scripting interface on KDE Plasma, `xfconf-query` on XFCE, and best effort everywhere else. The existing `wallpaper` crate can't be used. It only writes `picture-uri`, but GNOME in dark mode reads `picture-uri-dark`, so the wallpaper stays on yesterday's image; the `qdbus` it relies on was renamed in Plasma 6; and it starts a new `swaybg` process every time without ever cleaning it up, which leaks one process a day.

Problem 2 is a nasty one. InkCity has no Dock or taskbar icon, so the tray is its only entry point. But GNOME 45 and later ship without a tray, and registering a tray icon still "succeeds". The result is that after launching at login, the process is running, but the user can't find any way in. Now at startup InkCity probes D-Bus for a tray host, and if there isn't one, it just opens the settings window.

Problem 3 is easy to solve: on Wayland, `primary_monitor()` always comes back empty, so fall back to the monitor the current window is on, and then to the first monitor.

Problem 4 isn't solved yet. deb and rpm packages are left to the package manager, and InkCity doesn't overwrite them. An AppImage, which could update itself, can't be built: linuxdeploy rewrites the rpath of every ELF in `usr/bin`, after which `ldd` fails on the Bun-compiled sidecar; patching it back with patchelf shifts the offsets Bun uses to find its embedded code, and the binary segfaults.

## Releases

### Update Checks Returning 404

Tauri's updater requests `releases/latest/download/latest.json`, then downloads the new version, verifies its minisign signature and installs it. The problem is that as soon as a release is published, `releases/latest` points at it, while the installers for three platforms and `latest.json` are still being built and uploaded. Every update check in that window gets a 404. v0.3.0 shipped exactly like that, and the 404s lasted 7 to 10 minutes.

The fix is to create a draft first. Once all three platforms have built, signed and uploaded successfully, a separate job publishes it and marks it as latest. If any platform fails, the draft just stays there, and users keep using the last complete version.

### release-please Keeps Opening PRs

Later I handed releases over to release-please: commits follow Conventional Commits, it opens a release PR automatically, merging it creates the release and the tag, and the tag triggers the build.

Used together with draft releases, it had a strange problem: every time I merged a release PR, it immediately opened a new one that collected the entire repository history again, starting from `feat: v1`.

This is because GitHub doesn't create a tag for a draft release until it's published. But release-please relies on that tag both to trigger the build and to work out "which commits came after the last release". In the same run, right after creating the release, it goes on to compute the next PR. The tag doesn't exist yet at that point, so it starts counting from the beginning.

At first I added a step after it that created the tag by hand. But according to the logs, the extra PR was pushed at 09:36:10, and the tag was only created at 09:36:12, two seconds late. In other words, an external step simply can't get into a single release-please run.

Later I found that one line of config, `"force-tag-creation": true`, is all it takes: it makes release-please tag the draft as soon as it's created. Four extra PRs showed up in total, and none since I added this config.

### Five Versions in One Day

On August 8 I switched to a new icon, and that day I went all the way from v0.10.0 to v0.10.4.

On macOS 26, the icon has to be made as a layered `.icon` in Icon Composer and compiled into `Assets.car` by Xcode 26's `actool`; otherwise the old icon gets boxed into a gray rounded square. The trouble is that when this step fails, Tauri's bundler logs a single line and carries on. Signing and publishing all succeed, and only the icon is wrong.

Here's how the day went:

- v0.10.0: `squares` in `icon.json` was written as a list, but it only accepts the string `"shared"`.
- v0.10.1: `actool` crashed when the bundler ran it, yet the same command worked fine when I ran it by hand in a terminal. Only with `--verbose` did the real exception show up in the debug log. It's a Tauri bug that hasn't been fixed yet ([#15315](https://github.com/tauri-apps/tauri/issues/15315)).
- v0.10.2: I precompiled `Assets.car` myself to get around the bundler. The build passed, but the icon became a flat taupe square: `actool` had reversed the layer order and put the background layer on top, without any error. This version was "Latest" for 55 minutes.
- v0.10.3: The layer order was fixed, but the build failed on a check that hadn't changed: `assetutil | grep -q` exits as soon as it finds a match, `assetutil` gets SIGPIPE, and `pipefail` counts the whole pipeline as failed. This depends on timing, and the previous version just happened to pass.
- v0.10.4: Saved the output to a variable before matching. All green at last!

Draft releases can stop failed builds, but not builds that "succeed with the wrong result", which is how v0.10.2 slipped through. So after building, three extra things are now checked: that `Assets.car` exists, that `CFBundleIconName` is set, and that the layers are in the right order.

## Updates in Mainland China

Updates often failed for users in mainland China. When I looked into it, the map data had long had several CDNs as fallbacks, but updates depended on github.com alone. Specifically, there were these problems:

1. The update check request had no timeout;
2. The nearly 70 MB installer couldn't resume a download. Connections there can usually connect, they're just slow (a few dozen KB/s), or they get reset halfway, and every failure starts over from zero;
3. Before each background check, the app does a TCP handshake with `github.com:443`, and skips the check if it fails. The intent was to avoid the "just woke up, Wi-Fi not connected yet" case, but on a network that can't reach github.com, the handshake always fails. That means automatic updates were quietly switched off for an entire region.

Problem 3 was the hardest one to spot.

So, can we download from somewhere else? The precondition here is signing: the bundle must verify against the public key compiled into the app, and the updater only accepts higher versions. So a download source can at most make the download fail. It can't slip in a forged bundle or roll users back to an older version. With that in place, GitHub proxies run by individuals are safe to use. (The map data isn't signed, so that side only uses CDNs run by big companies.)

Before deciding on anything, I had the AI test 17 public proxies. Only 5 worked, but all of them supported HTTP Range, so resuming downloads was possible. The download strategy now is:

1. The origin, github.com, always comes first, then each proxy in turn;
2. The first pass is a bit "impatient": if the speed is still below 50 KB/s after 20 seconds, move on to the next one; the second pass has no speed limit;
3. When switching proxies, resume with `Range`, so nothing already downloaded is wasted;
4. The proxy list lives in its own file, compiled into the app as the default and refreshed from the main branch at runtime. (If the update path itself is broken, it can't be fixed by shipping a new version.)
5. The preflight now probes the origin and all the proxies in parallel, and continues if any one of them is reachable.

## About AI

I wrote this project with Claude Code as a pair programmer from the very first line. Roughly, I set the requirements, made decisions, checked the work and wrote the commits; it read code, looked things up, and wrote code and tests.

How clearly the requirements are written makes a big difference. The water section above is an example: the first time there was a single sentence, and the second time I wrote the requirements out one by one. Another time, before going to bed, I handed it a few GitHub issues. We agreed on the branch and commit formats, the issues were ordered by how clear their requirements were, and anything it wasn't sure about was to be written up in a doc for discussion. When I got up the next day, all 6 issues were done and committed.

Over time, some of my preferences turned into rules. The project memory has collected a dozen or so by now, such as considering Windows in every change, not letting temporary UI shift the layout, and leaving the commits to me.

As I see it, the AI is better at breadth: reading a dependency's source to confirm what something means, testing 17 proxies in a few minutes, remembering that `picture-uri-dark` only arrived in GNOME 42. But which cities are interesting, and whether a wallpaper looks good, are still for me to judge.

Checking the work is on me, too. While testing water, I set the system clock to 23:58. Two minutes later, the new day's wallpaper was nothing but background color, without a single road.

## Appendix: A `.git` That Keeps Growing

This problem has nothing to do with users. It only affects my own dev environment: the local `.git` kept growing, and `git gc` couldn't shrink it.

The reason is that the `data` branch is a fresh orphan commit every time, with no history shared with the previous one, so every fetch adds a whole new data tree of about 130 MB locally. Deleting the branch doesn't help either. The reflog of `refs/remotes/origin/data` records an entry on every fetch, each one pointing at the whole tree from that time, and `git gc` treats reflog entries as reachable until they expire after 30 days. At one point 42 fetches had piled up about 190 MB, and `git gc --prune=now` couldn't free a single byte.

The fix is a negative refspec so that `git fetch` skips this branch, plus immediate expiry for its reflog:

```bash
git config --add remote.origin.fetch '^refs/heads/data'
git config gc.'refs/remotes/origin/data'.reflogExpire now
```

(These two lines are now set up automatically by `pnpm install`.)

Tip: if your repository also has a branch maintained with orphan commits and force-pushes, keep an eye on the size of your local `.git`.

## Wrapping Up

Those are the main problems I ran into while building InkCity.

When I wrote this post, the schedule for October 8 had Ngerulmud, the capital of Palau. It's a capital made up only of government buildings, with zero permanent residents. That day's data is only 0.2 MB, so it will probably be a very empty wallpaper.

Things I might do next: split the macOS update bundle by architecture; move the sidecar out of `usr/bin` so a self-updating AppImage can be built; and build a website, plus a daily guess-the-city game.

If you'd like your desktop to show a new city every day, you can download InkCity from [GitHub Releases](https://github.com/RalfZhang/ink-city/releases/latest). Questions and ideas are welcome as [issues](https://github.com/RalfZhang/ink-city/issues), and Stars are welcome too.

## Thanks & References

Thanks to Jie Xu for designing the icon and the visual style of the maps.

Map data © OpenStreetMap contributors (ODbL); city list from GeoNames (CC BY 4.0).

- https://github.com/anvaka/city-roads
- https://github.com/gravitystorm/openstreetmap-carto
- https://github.com/googleapis/release-please
- https://github.com/tauri-apps/tauri/issues/15315
