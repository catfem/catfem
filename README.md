## hi, i'm catzerone :3

i'm from taiwan and i like making free stuff for people i know: my school, my robotics team, a minecraft server, my discord friends. most of it runs on cloudflare, and a lot of it is in both english and chinese because that's who ends up using it.

here's what i've been up to.

### [8806web](https://github.com/catfem/8806web)

this is the one i'm working on right now. it's a concept sponsorship site for FRC team 8806 (OLPDL), based on the team's 2025 sponsorship proposal. i styled it like the team's own engineering drawings, so there are dimension lines and part numbers all over it, and the title block in the corner asks "approved by: your brand?"

the fun part is the 3D robot (three.js). you can x-ray it, pull it apart into parts with prices on them, and type in a company name to see it on the robot. there's also a pledge builder where you pick which parts you want to sponsor. no build step, it's just html, css and js.

### [ckgsh-classtable](https://github.com/catfem/ckgsh-classtable)

an API for my school's (崇光中學) timetables. you ask for a class, a teacher or a room and get the schedule back as JSON, and it's open to anyone who wants to build something with it. it lives at [classtable-api.ctze.workers.dev](https://classtable-api.ctze.workers.dev/api/terms).

you can also sign up and get your timetable emailed to you every morning. the emails go out through a small SMTP client i wrote on top of cloudflare workers' raw TCP sockets.

### [catchess](https://github.com/catfem/catchess)

a chess app for playing and analysing games. stockfish runs right in your browser for the analysis, and there are maia bots from 1100 to 1900 if you'd rather play something that makes human mistakes. it labels your moves from brilliant down to blunder, knows when you're still in opening theory, and has PGN import, clocks and online rooms so you can play a friend.

built with react, typescript, vite, tailwind and zustand, with cloudflare durable objects and D1 behind it.

### [mapartcraft-ai](https://github.com/catfem/mapartcraft-ai)

my fork of [rebane2001's MapartCraft](https://github.com/rebane2001/mapartcraft), the minecraft map art generator. i added gemini so it can look at your image and suggest settings, and got the old build deploying on cloudflare pages. it's archived now.

### [_Doc](https://github.com/catfem/_Doc)

the wiki for 貓芽 (catbud.net), a minecraft server. it's 80-something pages in chinese about the server's custom items, menus and features.

### a discord bot (private)

a pretty big discord.py bot, around 6000 lines, for my community. it handles temporary voice channels, a relationship and affection system, pets, and it can draw a map of who's connected to who in the server.

### what i use

react, typescript, vite, tailwind and zustand when a project needs them, and plain html/css/js when it doesn't. three.js for 3D. cloudflare workers, pages, D1 and durable objects for pretty much every backend. python for bots. stockfish, maia and chess.js for chess, and gemini when i want some AI in there.

---

if you want to talk about chess engines, FRC, cloudflare or minecraft, open an issue on any of my repos :3
