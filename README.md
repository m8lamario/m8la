# M8LA — Portfolio di Mario Mottola

Portfolio personale di **Mario Mottola** (M8LA), 18 anni, studente di informatica all'ITIS Castelli di Brescia. Sito single-page con sfondo interattivo a griglia di quadrati, scroll fluido e design scuro.

**Demo live:** [https://m8la.tech](https://m8la.tech)

## Funzionalità

Il sito è una pagina unica (`app/page.tsx`) composta da queste sezioni:

- **Preloader** — schermata iniziale con logo M8LA e barra di avanzamento; precarica le foto della sezione passioni.
- **Hero** — titolo pixel `Mario M8LA`, ruoli in scramble text e pulsanti verso progetti e contatti.
- **About** — bio, età, città, scuola e classe.
- **Web Dev** — elenco delle competenze tecniche (frontend, backend/DB, tools).
- **Experience** — timeline delle esperienze (stage, lavoro e percorso scolastico).
- **Projects** — progetti in evidenza, con pulsante per mostrare gli altri. Ogni card può avere link live e GitHub.
- **Oltre il codice** — fotografia (galleria a scorrimento) e progettazione 3D.
- **Contact** — email, LinkedIn, GitHub e Instagram.

Altre caratteristiche presenti nel codice:

- Sfondo canvas a griglia di quadrati che reagisce al mouse (`components/background/GridCanvas.tsx`).
- Smooth scroll con Lenis su dispositivi con puntatore fine (`components/layout/SmoothScroll.tsx`).
- Animazioni di ingresso con Framer Motion.
- Vercel Analytics e Speed Insights nel layout.

I testi, i progetti, le esperienze, le skill e i link di contatto stanno in `lib/constants.ts`.

## Stack

Ricavato da `package.json` e dalla struttura del repository:

| Tecnologia | Ruolo |
|---|---|
| [Next.js](https://nextjs.org/) 14 (App Router) | Framework |
| React 18 | UI |
| TypeScript | Linguaggio |
| CSS Modules + CSS globale | Stile |
| Framer Motion | Animazioni |
| Lenis | Smooth scroll |
| Canvas API | Sfondo a griglia |
| `@vercel/analytics` | Analytics |
| `@vercel/speed-insights` | Metriche di performance |

Font: Space Grotesk tramite `next/font`.

## Avvio in locale

Serve Node.js. Dalla root del repository:

```bash
npm install
npm run dev
```

Apri [http://localhost:3000](http://localhost:3000).

Altri script in `package.json`:

```bash
npm run build    # build di produzione
npm run start    # avvia la build
npm run lint     # next lint
```

## Contatti

- GitHub: [https://github.com/m8lamario](https://github.com/m8lamario)
- LinkedIn: [https://www.linkedin.com/in/mario-mottola-250218306/](https://www.linkedin.com/in/mario-mottola-250218306/)
