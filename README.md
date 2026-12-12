# Sopsortering

Sopsortering is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://sopsortering.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/sopsortering

> Kotten har varit i staden och handlat. En sak i taget står på bänken — dra den till rätt tunna: papper, plast eller mat. Sex saker, sedan fest. Tränar vad saker är gjorda av, återvinning och nya ord.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## Lgr22

- Biologi årskurs 1–3, Material och ämnen: ”Hur material kan sorteras efter några egenskaper, till exempel utseende, om de är magnetiska och om de flyter eller sjunker i vatten. Hur materialen kan återvinnas.” (BI.1-3.4.1)
- Geografi årskurs 1–3, Att leva i världen: ”Miljöfrågor utifrån elevens vardag, till exempel frågor om trafik, energi och livsmedel.” (GE.1-3.3.1)
- Svenska årskurs 1–3, Språkbruk: ”Ord och begrepp för att på ett varierat sätt uttrycka känslor, kunskaper och åsikter.” (SV.1-3.4.2)

## About this app

Kotten har varit i staden och handlat. En sak i taget står på bänken — mjölkkartong,
tidning, plastflaska, bananskal — och barnet drar den till rätt tunna: **papper**,
**plast** eller **mat**. Sex saker, sedan fest där alla nio sakerna sorteras fritt.

- Live: https://sopsortering.shipholm.dev
- Ålder: 4–7 år. Ingen läsning krävs — rösten säger sakens namn, tunnorna har färg och bild.
- Ingen förlust, inga minuspoäng. Fel tunna ger ett vänligt nej och skakar till; efter två
  försök lyser rätt tunna. Tunnlocket öppnar sig när saken är på väg ner.
- Tryck på en tunna fungerar också när saken står på bänken, om barnet hellre pekar än drar.

## Vad det tränar

Sortering efter **material** — en annan egenskap än färg och storlek som Två sätt att
sortera (post 24) använder. Barnet måste känna igen vad saken är gjord av (papper, plast,
matrester) och hålla två saker i huvudet samtidigt: vad saken är och vad tunnan tar.
Nio ritade saker ger också ordförråd: mjölkkartong, tidning, äggkartong, flaska,
plastpåse, yoghurtburk, bananskal, äppelskrutt, brödskiva. Det är samma vardagskunskap
som förskolans återvinning bygger på, men utan regler och utan att något kan gå förlorat.

## AI i appen

Innehållet (sakerna, meningarna Kotten säger och upplägget) är skrivet av en AI när
spelet byggdes och ligger färdigt som data i appen. **Inget skickas till AI när barnet
spelar**, inget barns data lämnar enheten och barnet kan inte få ett oväntat svar.
Rösterna är förinspelade filer som ligger i appen.

## Teknik

En sida, ingen server, inga beroenden. `index.html` + `app.js` (canvas), `kotten.js`
(figuren), `ljud/` (förinspelad svensk röst), `sw.js` (offline) och
`manifest.webmanifest` (hemskärm). Allt ritas i canvas — inga emoji, inga externa bilder.

Testkrok: `window.__ss` med `state()`, `start()`, `svar(i)`, `dra(i)`, `svaraFest(i, tunna)`,
`festItem(i)`, `layout()` och `errs()`.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
