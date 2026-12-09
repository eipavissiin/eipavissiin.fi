# Fontit

## Bagel Fat One

`bagel-fat-one-latin.woff2` — Bagel Fat One, latin-subset, 24 kB.
Tipat on! -sivun otsikot. Alkuperäinen fontti on 1,6 Mt, koska siinä on
korealaiset merkit. Lisenssi: SIL OFL 1.1, ks. `OFL-BagelFatOne.txt`.

## Fraunces (Black, SOFT 100)

`fraunces-black-soft-latin.woff2` — Fraunces-muuttuvasta fontista
kiinnitetty instanssi (wght 900, SOFT 100, WONK 0, opsz 72), latin-subset,
19 kB. Tipat on! -sivun esiintyjälista: pehmeä musta antiikva on
lähin vapaa korvike julisteen Cooper Blackille.
Lisenssi: SIL OFL 1.1, ks. `OFL-Fraunces.txt`.

Molemmat tehtiin näin (fonttityökalut: `pip install fonttools brotli`):

```sh
fonttools varLib.instancer "Fraunces[SOFT,WONK,opsz,wght].ttf" \
  wght=900 SOFT=100 WONK=0 opsz=72 -o fraunces-black-soft.ttf
pyftsubset <fontti>.ttf --flavor=woff2 --layout-features='*' \
  --unicodes="U+0000-00FF,U+0131,U+0152-0153,U+02BB-02BC,U+02C6,U+02DA,U+02DC,U+2000-206F,U+2074,U+20AC,U+2122,U+2190-2193,U+2212,U+2215"
```

## Great Vibes

`great-vibes-latin.woff2` — Great Vibes, latin-subset, 42 kB.
Lisenssi: SIL Open Font License 1.1, ks. `OFL-GreatVibes.txt`.

Fontti on **repossa**, ei CDN:ssä. Syy on sama kuin miksi julisteen
README varoittaa Impactista: jos otsikkofontti haetaan muualta tai
oletetaan käyttäjän koneelta, se puuttuu joltakulta ja sivu näyttää
väärältä. Skriptifontin kohdalla varajärjestelmä on erityisen ruma —
`cursive` on eri fontti joka koneella.

Subset on vain latin. Se kattaa ä:n ja ö:n (U+00E4, U+00F6), eli
"Eipä Vissiin!" renderöityy oikein. Jos sivulle joskus tulee kyrillistä
tai kreikkaa, hae laajempi subset osoitteesta
<https://fonts.google.com/specimen/Great+Vibes>.
