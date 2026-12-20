# Kerstballen Schieten

Een realistisch kerst-boogschietspel voor in de browser. Schiet met pijl en boog glazen kerstballen uit een besneeuwde kerstboom.

## Spelen

Open `index.html` in een browser. Het spel werkt op computer en telefoon (staand en liggend).

- Richt met muis of vinger, houd ingedrukt om de boog op te trekken en laat los om te schieten.
- Toetsenbord: pijltjes omhoog/omlaag om te richten, spatiebalk ingedrukt houden en loslaten om te schieten.
- Elk level staat de boom verder weg (20 tot 84 meter). Vanaf level 2 waait het.
- Verdien sterren en koop in de winkel bogen en pijlen met voordelen en skins.

## Op je beginscherm zetten

Open de speelpagina op je telefoon en kies:

- **iPhone (Safari):** Deel-knop, dan "Zet op beginscherm".
- **Android (Chrome):** menu met de drie puntjes, dan "App installeren" of "Toevoegen aan startscherm".

Daarna start het spel als een app, schermvullend, en werkt het ook zonder internet.

## Opmerking over de topscores

De gedeelde topscorelijst gebruikt de database van het Claude-artifact waarin dit spel is gemaakt. Buiten dat artifact (bijvoorbeeld op GitHub Pages) bewaart het spel de topscores alleen lokaal in de browser.

## Weekscores (eenmalig uitvoeren in Supabase)

De topscores zijn per week (maandag 00:00 tot zondag, Nederlandse tijd). Elk afgerond spel wordt ook anoniem
opgeslagen, ook als de speler zijn naam niet bewaart. Voer dit eenmalig uit in Supabase > SQL Editor:

```sql
alter table public.scores add column if not exists created_at timestamptz not null default now();
alter table public.scores add column if not exists game_id text;
alter table public.scores add column if not exists named boolean not null default true;
alter table public.scores add column if not exists deer_left int;
create index if not exists scores_week_idx on public.scores (named, created_at desc, score desc);
```

- `named = true`: score met naam (komt op het scorebord).
- `named = false`: anoniem geregistreerd spel (alleen voor statistiek). Hetzelfde spel heeft dezelfde `game_id`.
