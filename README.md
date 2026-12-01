# Wordris

Wordris är ordtetris för nybörjarläsare i låg- och mellanstadiet. Bokstäver faller ner på
spelplanen och barnet styr dem till rätt plats för att bilda ett svenskt ord. Bokstäver kan
sparas i boken, men de som hamnar i elden brinner upp.

**Spela:** https://ordspel.skolappar.org · En del av [Skolappar](https://www.skolappar.org) – pedagogiska appar av föräldrar · öppen källkod (MIT)

![Wordris](public/kort.png)

Körs fristående.

## Vad du kan göra

- **Bilda ord** av fallande bokstäver på en spelplan med 7 × 12 rutor. Orden är högst sju
  bokstäver och kommer från fem kategorier: kända figurer, städer, djur, mat och julord.
- **Styr** med piltangenterna och håll in mellanslag för att släppa snabbt. På mobil och
  surfplatta finns stora knappar under spelplanen.
- **Boken**: styr en bokstav dit för att spara den. Tryck på en sparad bokstav så läses den upp.
- **Elden**: bokstäver som når elden brinner upp. När tio bokstäver har brunnit är spelet slut.
- **Smart slump**: de flesta nya bokstäver hör till ordet, och brända bokstäver kommer inte
  tillbaka.
- **Tre hastigheter**: lätt, normal och svår.
- **Uppläsning** av händelser med webbläsarens svenska röst. Ljudet går att stänga av.
- Paus, starta om, poäng och antal klarade ord.

## Kom igång

```bash
npm install
npm run dev        # utvecklingsserver
npm run build      # produktionsbygge till dist/
npm run build:dev  # bygge i utvecklingsläge
npm run preview    # förhandsgranska bygget
npm run lint       # eslint
```

Docker-bygget använder Node 22. Spellogiken har tester i `src/models/*.test.ts`. De körs med
`npx vitest run`, eftersom det inte finns något npm-skript för dem.

## Docker

```bash
docker build -t wordris .
docker run --rm -p 8080:8080 wordris
```

Bygget serveras av nginx med `deploy/nginx.conf`.

## Integritet

- Inget konto, ingen inloggning, inga kakor och ingen analys.
- Inga anrop till externa servrar, och ingenting sparas på enheten (ingen `localStorage`).
- Uppläsningen använder webbläsarens inbyggda talsyntes (`speechSynthesis`).
- Typsnittet Fredoka följer med appen (`public/fonts/`).

## Struktur

```
index.html                      startskärm, metadata
src/
  pages/Index.tsx               sidan med spelet
  controllers/useGameController.ts  spelloop, tangentbord, händelser
  models/GameModel.ts           spelregler: fall, bok, eld, ord, bokstavsurval
  models/SoundModel.ts          uppläsning
  constants/gameConstants.ts    planens storlek, hastigheter, max antal brända
  constants/wordBank.ts         ordlistan
  components/GameBoard/         spelplan, hastighet, ljudknapp, touchkontroller
  components/SidePanel/         sparade och brända bokstäver
deploy/nginx.conf               nginx-konfiguration för containern
```

## Licens

MIT – se [LICENSE](LICENSE).

## Play it

**https://wordris.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/3ec94a23-35f9-4b03-9442-e5e0d94996ea

> Ordtetris där bokstäver faller och ska bilda ordet i mitten. Bokstäverna samlas i boken när du klarar ett ord.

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

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
