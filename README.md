# Kasinot

Kasinot is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://kasinot.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/kasinot

> Snurra hjulet, slå tärningen och dra ett kort tillsammans med Marre – och se vilka resultat som kommer oftast. Tur och statistik för de minsta.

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

## About this app

Ett litet tur- och statistikspel för barn 4–6 år, med Kotten. Tre maskiner i samma
skärm: **HJUL**, **TÄRNING** och **KORT**. Man trycker på den stora knappen och ser
vad som händer – och efter varje drag fylls stapeldiagrammet längst ner på hur många
gånger varje sak har kommit.

Inget kan förloras, inget kostar pengar, ingen reklam och inget som sparas om barnet.

## Så spelar man

1. Välj maskin med flikarna högst upp.
2. På hjulet: tryck på den färg du tror kommer upp – "Vilken tror du?". Sedan på den
   stora runda knappen (SNURRA / SLÅ / DRA).
3. Titta vad det blev – ordet står kvar ovanför knappen. Gissade du? Då står det
   "Du gissade rätt!" eller "Du gissade fel" ovanför färgerna, och sammanfattningen
   efter tolv drag räknar hur många gissningar som stämde.
4. Efter tolv drag kommer en liten sammanfattning: vad som kom oftast, och alla
   resultat i stapeldiagrammet. Tryck **IGEN** för att börja om.
5. Frågetecknet högst upp berättar vad statistik är: att räkna hur många gånger något
   kommer upp. Många drag – alla färger ungefär lika ofta. Ett enda drag – liten chans
   att gissa rätt (lika liten som ketchup på glassen eller korv med sylt).

## Teknik

- Ren HTML, CSS och JavaScript på en `<canvas>` (ingen p5.js, inga beroenden).
- Allt ritas i en enda renderloop, alla tryckytor är minst 44 px.
- Ljud via WebAudio (korta toner, inga filer).
- Service worker cachar appen så den startar utan nät (registreras bara på https).
- Stjärnorna sparas i `localStorage` på enheten (bara en siffra, inget om barnet).

## På iPad

Spelet är byggt för pekskärm: landskap 1194×834, porträtt 834×1194 och mobil
390×844 är provspelade. Inga hovrings­effekter, inga små kryss, ingen text som
måste läsas för att komma vidare.

## Provkör lokalt

```bash
python3 -m http.server 8133
# öppna http://127.0.0.1:8133/
```

## Live

https://kasinot.shipholm.dev — byggs från `enzotown/kasinot` och deployas vid push.

## Lärarhandledning

`larare.html` kopplar spelet till Lgr22 (matematik: sannolikhet och statistik,
årskurs 1–3).

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
