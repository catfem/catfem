## hi, i'm catzerone :3

full-stack *free stuff* engineer from taiwan 🇹🇼

i build things for the people around me: my school, my robotics team, my minecraft server, my discord friends, and anyone who wants to get better at chess. it's all free, most of it runs on cloudflare's edge, and a lot of it speaks both english and 繁體中文.

### 🛠️ things i've built

#### 🤖 [8806web](https://github.com/catfem/8806web) · *what i'm working on right now*

a concept sponsorship site for **FRC Team 8806 (OLPDL)**, built from the team's 2025 sponsorship proposal. the whole page is drawn as the team's own engineering drawing set: sheet headers, dimension lines, BOM balloons, and a title block that asks *"approved by: your brand?"*

- a click-driven **three.js** robot you can x-ray, explode into priced parts, and preview your company's logo on
- a "sponsor a part" pledge builder and a full-season budget breakdown, all generated from one `data.js`
- bilingual EN / 繁中, no build step, 3D only loads when you scroll near it, and it respects reduced motion

`HTML` `CSS` `JavaScript` `Three.js` `Lenis` `GitHub Pages`

#### 📅 [ckgsh-classtable](https://github.com/catfem/ckgsh-classtable)

a public JSON API for my school's (崇光中學) timetables. it reads the school's timetable system and serves every class, teacher, room and week as clean JSON with CORS on, so anyone can build on top of it.

- live at [`classtable-api.ctze.workers.dev`](https://classtable-api.ctze.workers.dev/api/terms)
- accounts with magic-link login, plus a daily cron that emails subscribers their timetable
- the emails go out through an SMTP client i wrote on raw TCP sockets inside a worker

`TypeScript` `Cloudflare Workers` `D1` `Cron Triggers`

#### ♟️ [catchess](https://github.com/catfem/catchess)

a chess play + analysis app.

- **stockfish** (WASM, in a web worker) for analysis, with an eval bar and an eval graph
- **maia** opponents (1100–1900) that play like real humans instead of like a computer
- move labels from *brilliant* to *blunder*, with an ECO opening book to spot book moves
- PGN import, chess clocks, and online rooms on Cloudflare Durable Objects

`React` `TypeScript` `Vite` `Tailwind CSS` `Zustand` `chess.js` `Cloudflare Pages` `D1`

#### 🗺️ [mapartcraft-ai](https://github.com/catfem/mapartcraft-ai)

my fork of [rebane2001's MapartCraft](https://github.com/rebane2001/mapartcraft), the in-browser minecraft map-art generator. i added **Gemini**-powered image analysis that suggests generation settings, and got the old react-scripts build deploying on Cloudflare Pages. *(archived)*

`React` `Gemini API` `Cloudflare Pages`

#### 🌱 [_Doc](https://github.com/catfem/_Doc)

the wiki for **貓芽 (catbud.net)**, a minecraft server: 80+ pages in 繁體中文 covering custom items, menus, features and commands.

#### 💬 a discord bot *(private)*

a ~6,000-line discord.py bot for my community: temporary and private voice channels, a relationship and affection system, pets, and a whole-server relationship map drawn with networkx + matplotlib.

`Python` `discord.py` `matplotlib` `networkx` `Pillow`

### 🧰 what i actually reach for

- **frontend:** React + TypeScript, Vite, Tailwind CSS, Zustand, or plain HTML/CSS/JS with no build step when the page doesn't need one
- **3D & motion:** Three.js, Lenis
- **backend:** Cloudflare Workers, Pages, D1, Durable Objects and Cron Triggers, with Node.js for tooling
- **chess:** Stockfish, Maia, chess.js, react-chessboard
- **AI:** Gemini API
- **python:** discord.py, matplotlib, networkx, Pillow

### ✨ how i like to build

- **for real people:** almost everything here started because someone i know needed it
- **free to run:** static pages and the edge first, so nothing costs anyone money to keep up
- **bilingual by default:** english and 繁體中文, because that's who uses my stuff
- **works without the fancy parts:** no WebGL, no JavaScript, reduced motion, slow phone? it should still work

---

*if you want to chat about chess engines, cloudflare workers, FRC, or minecraft, open an issue on any of my repos :3*
