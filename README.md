# eipavissiin.fi

Eipä Vissiin! -festarin sivusto. Yksi hakemisto per vuosi, juuressa
seuraavan tapahtuman sivu.

**Tuotannossa: <https://eipavissiin.fi>** — Netlify rakentaa ja julkaisee
automaattisesti jokaisesta `main`-haaraan työnnetystä commitista.

Ei build-vaihetta, ei riippuvuuksia, ei frameworkkia. Pelkkää HTML:ää,
CSS:ää ja yhtä itse hostattua fonttia.

```
.
├── index.html          Tipat on! 8.–9.1.2027 (seuraava tapahtuma)
├── css/
│   ├── tipat-on.css
│   └── save-the-date.css
├── fonts/              Bagel Fat One, Fraunces, Great Vibes (OFL)
├── assets/
│   ├── tipat-on/       nenä ja pisara julisteesta leikattuna
│   └── social/         og-kuvat ja ikonit
├── favicon.png
├── 2027/
│   └── index.html      2027: save the date (11.9.2027)
├── 2026/               ← koko vuoden 2026 sivusto, arkistona
│   ├── index.html      festarisivu
│   ├── poster.html     A3-juliste
│   ├── poster-print.html  painovalmis juliste (generoitu)
│   ├── sticker.html    pyöreä tarra
│   ├── rider.html      tekninen rider (noindex)
│   ├── README.md       ← vuoden 2026 dokumentaatio
│   ├── bin/, css/, assets/
│   └── favicon.png
├── bin/eipa-serve
├── netlify.toml        ohjaukset ja headerit
├── robots.txt
└── sitemap.xml
```

## Tipat on! (juurisivu)

Talvitapahtuma Toppila Klubilla pe–la 8.–9.1.2027. Ilme tulee suoraan
julisteesta (`Eipa_vissiin_Tipat_on_A3_vaaka.pdf`): keltainen tausta,
70-luvun pallokirjaimet ja nenä, josta tippuu.

- **Nenä** (`assets/tipat-on/figure.webp`) on leikattu julisteen kuvasta
  läpinäkyväksi, jotta tekstit voivat olla oikeaa HTML:ää. Kuvan ylä- ja
  oikea reuna ovat julisteen reunaa, joten se on aina kiinni sivun ylä-
  ja oikeassa reunassa.
- **Fontit:** Bagel Fat One (otsikot) ja Fraunces Black SOFT 100
  (esiintyjät, Cooper Blackin tilalla). Ks. `fonts/README.md`.
- **Liput:** <https://liput.toppilaklubi.com/events/eipa-vissiin-tipat-on-2027-01-08>
- **Facebook:** <https://www.facebook.com/events/1702121791625568>

Tapahtuman jälkeen: siirrä sivu omaan hakemistoonsa (esim.
`/tipat-on-2027/`) ja palauta `/2027/`:n save the date juureen, ks.
"Uuden vuoden lisääminen".

## Vuoden 2027 sivu (/2027/)

Teema on **häämessut**, joten sivu on kutsukortti: norsunluu,
kullanruskea, kaunokirjoitusotsikko ja paljon tyhjää. Mitään 2026:n
90-luvun ilmettä ei ole tarkoituskaan kantaa mukana — se jää arkistoon.

Otsikkofontti **Great Vibes** on repossa eikä CDN:ssä, ks.
[`fonts/README.md`](fonts/README.md). Skriptifontilla varajärjestelmä on
erityisen ruma: `cursive` on eri fontti joka koneella.

## Vanhat osoitteet

Vuoden 2026 sivusto oli aiemmin juuressa. Siirto `/2026/`-hakemistoon
rikkoisi jaetut linkit, joten vanhat osoitteet ohjataan `netlify.toml`:ssa:

| Vanha | Uusi |
|---|---|
| `/poster.html` | `/2026/poster.html` |
| `/poster-print.html` | `/2026/poster-print.html` |
| `/sticker.html` | `/2026/sticker.html` |
| `/rider.html` | `/2026/rider.html` |
| `/assets/*` | `/2026/assets/*` |

**Juurta ei ohjata.** Painetussa julisteessa ja tarrassa lukee
`EIPAVISSIIN.FI`, ja sen kuuluu viedä tulevaan tapahtumaan eikä
menneeseen. Siksi `/2026/`:n etusivulla on banneri joka kertoo kummasta
vuodesta on kyse.

`/assets/*` on ohjattu ilman `force`-lippua, joten Netlify tarjoaa ensin
oikeasti olemassa olevan tiedoston. 2027:n og-kuva ja ikonit löytyvät
siis normaalisti, ja vain puuttuvat polut ohjataan arkistoon. `/css/*` ja
`/fonts/*` eivät ole ohjauslistalla lainkaan, koska niissä on 2027:n omat
tiedostot.

## Uuden vuoden lisääminen

1. `git mv` nykyinen juurisivu uuteen vuosihakemistoon.
2. Kirjoita absoluuttiset polut (`/css/…`, `/assets/…`) muotoon
   `/<vuosi>/…`. Myös `og:image`, `og:url` ja CSS:n `url()`.
3. Lisää vanhat osoitteet `netlify.toml`:n ohjauksiin.
4. Lisää arkistobanneri vanhan vuoden etusivulle.
5. Päivitä `sitemap.xml`.

## Paikallinen esikatselu

Absoluuttiset polut vaativat palvelimen — tiedoston avaaminen selaimessa
ei riitä.

```sh
cd eipa-vissiin
python3 -m http.server 8000
```

Tipat on: <http://localhost:8000/> · 2027: <http://localhost:8000/2027/> ·
2026: <http://localhost:8000/2026/>

Huom: `python3 -m http.server` ei lue `netlify.toml`:ia, joten ohjaukset
eivät toimi paikallisesti. Vanhat osoitteet kannattaa testata vasta
julkaistulta sivustolta.

## Julkaisu

- **Repo:** `eipavissiin/eipavissiin.fi` (julkinen)
- **DNS:** Netlify DNS, nimipalvelimet `dns1–dns4.p08.nsone.net`
- **Sertifikaatti:** Let's Encrypt, uusiutuu automaattisesti
- **Ohjaukset:** `www` → apex, HTTP → HTTPS

```sh
git push origin main
```

> **Repo on julkinen.** Netlifyn ilmaistaso ei julkaise organisaation
> omistamia yksityisiä repoja. Mitään salaista täällä ei ole, eikä sellaista
> pidä lisätä.

> **Sähköposti.** Koko DNS on Netlifyllä. Jos joskus haluat
> `@eipavissiin.fi`-osoitteet, MX- ja TXT-tietueet lisätään **Netlifyn**
> DNS-paneeliin, ei rekisteröijälle. Rekisteröijälle lisätyt tietueet eivät
> tee mitään, ja posti hajoaa hiljaisesti.

## Historia

| Vuosi | Teema | Yleisöä |
|---|---|---|
| 2025 | Alakoulun disco, vahaliidut | 47 |
| 2026 | Yläkoulun disco, clipart | 51 |
| 1/2027 | Tipat on! (Toppila Klubi) | — |
| 2027 | Häämessut | — |
