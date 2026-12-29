<picture>
  <source media="(prefers-color-scheme: dark)" srcset="art/band-dark.svg">
  <img src="art/band-light.svg" width="100%" alt="A band of blue tiles. Squares on the left turn into the pentagons of Cairo's pavements, then into basket-weave bricks on the right.">
</picture>

# Ahmed Magdy

I'm a full-stack software engineer in Cairo. I build web and mobile products, and often the backends behind them, with TypeScript, React, Postgres and Flutter. Some I start from nothing; others I take over partway and release.

I've freelanced since 2019, and since September 2026 I've been Technology Lead at Circles Group. I'm open to remote engineering work, contract or long term, with teams in Europe, the US and Canada. Cairo shares the European working day and overlaps with mornings on the US East Coast. Write to [ahmedkassim157@gmail.com](mailto:ahmedkassim157@gmail.com) or find me on [LinkedIn](https://www.linkedin.com/in/ahmed-magdy-b0b5381b2/).

## Selected work

<p>
<a href="https://todonado.com/"><img src="art/todonado.jpg" width="31.5%" alt="Todonado's home page: today's plan under a bar showing 5 and a half of 6 hours planned"></a>
<a href="https://circlesgroup.sa/"><img src="art/circles-studios.jpg" width="31.5%" alt="The Circles Studios opening: a helix of glowing particles beside the words We code living systems"></a>
<a href="https://www.tuktalkthai.com/"><img src="art/tuk-talk-thai.jpg" width="31.5%" alt="Tuk Talk Thai's home page: a flashcard teaching the Thai for hello"></a>
</p>

**[Todonado](https://todonado.com/)** · sole engineer<br>
A day planner that adds up how long your tasks will take and warns you before you plan more than the day can hold. The product, the billing and the self-hosted stack it runs on are my work. AI agents can plan in it too, through its own MCP server, and never with more access than the person who connected them.<br>
<sub>TypeScript, React, Postgres with row-level security, Stripe, Docker</sub>

**[Circles Studios](https://circlesgroup.sa/)** · technology lead and developer<br>
The studio's website, in English and Arabic: one long WebGL scene that moves as you scroll, down or back up. The words are ordinary HTML over the scene, so the page still reads when WebGL is missing or motion is turned off.<br>
<sub>Astro, React, three.js, GLSL, Blender</sub>

**[Tuk Talk Thai](https://www.tuktalkthai.com/)** · sole engineer<br>
A Thai course for people who want to speak first, with 96 guided lessons and spaced repetition. The guided lessons keep working when the connection drops, and signing in adds your account's finished lessons to the ones already on the device.<br>
<sub>React, Supabase, service workers, Web Speech</sub>

**[Twin Cats](https://twincats.sa/)** · mobile app<br>
A cat-care and shopping app in Arabic and English. I took over the codebase from its first developer and added packages, promotions, native in-app payments with Apple Pay, and signed release builds, through to the versions now on the [App Store](https://apps.apple.com/sa/app/twin-cats/id6742356221) and [Google Play](https://play.google.com/store/apps/details?id=sa.nawadir.app).<br>
<sub>Flutter, Riverpod, Codemagic</sub>

Also: [Life Circles](https://lifecircles.sa/en), a bilingual site with its own content dashboard and meeting booking · [Qissah](https://qissah.sa/), an events platform I took over and extended, website and server · [Malahi](https://malahi.com/), website contributions · [Hustle Book Vault](https://hustlebookvault.com/), a WordPress bookshop and its publishing tools.

## Code you can read

The products above are commercial or belong to clients, so their code is private. These two are public:

- **[wasl](https://github.com/ahmedmagdy1987/wasl)** is a small JavaScript library that rewrites one Arabic word into another on screen. Most typing effects break or redraw the joins between Arabic letters; this one keeps them. Its tests compare real pixels in Chromium, Firefox and WebKit, and its README says where that stops holding. [Demo](https://ahmedmagdy1987.github.io/wasl/)
- **[cairo-tiling](https://github.com/ahmedmagdy1987/cairo-tiling)** draws the pavement at the top of this page as a live WebGL floor, with one number that changes its shape. [Demo](https://ahmedmagdy1987.github.io/cairo-tiling/)

I also wrote **[seven engineering notes](NOTES.md)** drawn from the private work: the problem, the choice and the cost.

## How I work

- **I design for what can go wrong.** Interrupted payments, duplicate events and lost connections shape the data model and the tests.
- **I build Arabic and English together.** Right-to-left is there from the first layout.
- **I use AI agents, and I answer for the result.** They draft most of the code in my recent work, and most of the commits credit them by name. The engineering is my responsibility: the architecture, code review, what has to be tested, and when a release goes to production. When something I shipped breaks, it's mine to fix.

## Experience

- **Circles Group:** Technology Lead, since September 2026
- **Life Circles:** I build and look after the website, since May 2026
- **Hustle Book Vault LLC:** software and digital products, including Todonado and Tuk Talk Thai, since November 2025
- **Freelance:** web, mobile, WordPress and automation, since 2019
