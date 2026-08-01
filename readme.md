# OIKONOMOS.RS — statički sajt

## Sadržaj paketa

- `index.html` — glavna prodajna stranica
- `procena-rizika.html` — funkcionalni OIKONOMOS Risk Radar
- `assets/styles.css` — responzivan teget/plavo/sivi dizajn
- `assets/script.js` — navigacija, animacije i kontakt forma
- `assets/risk-radar.js` — pitanja, bodovanje, nalazi i lokalno čuvanje procene
- `assets/logo-mark.svg` — novi pojednostavljeni znak „ukorenjenog sistema“
- `assets/petra-sili-placeholder.svg` — rezervni prikaz fotografije
- `privatnost.html`, `uslovi.html` — pravne stranice sa punom navigacijom
- `mapa-sajta.html` — pregledna mapa za posetioce
- `sitemap.xml` i `sitemap.xsl` — tehnička mapa za pretraživače sa čitljivim prikazom
- `robots.txt`, `manifest.webmanifest` — tehnička osnova

## Fotografija Petre

Početna stranica prvo učitava `assets/petra-sili.jpg`. Ako fajl ne postoji, automatski prikazuje rezervnu ilustraciju.

Sačuvajte izabranu fotografiju pod tačnim nazivom:

```text
assets/petra-sili.jpg
```

Preporučeni odnos stranica je 4:5, najmanje 800 × 1000 px. Prikaz na sajtu je već podešen za pravilno kadriranje.

## Objava preko cPanela

1. Uđite u `public_html` domena `oikonomos.rs`.
2. Napravite rezervnu kopiju postojećeg sadržaja.
3. Otpakujte sve fajlove direktno u `public_html`.
4. Proverite da se `index.html` nalazi direktno u tom folderu.
5. Uključite SSL i preusmerenje sa HTTP na HTTPS.
6. Proverite početnu, Risk Radar, pravne stranice i kontakt formu.

## Kontakt forma

Forma ne koristi bazu podataka. Otvara korisnikov e-mail program sa pripremljenom porukom za `petra.shili@gmail.com`. U poruku ulaze ime, firma, PIB, e-mail, telefon i opis problema.

## Risk Radar

Aplikacija radi bez servera. Odgovori se računaju u pregledaču i mogu se lokalno sačuvati u `localStorage`. Rezultat je signalna procena, ne bonitetna ocena, revizorsko mišljenje ili dokaz nepravilnosti.

## Lokalni pregled

U folderu sajta pokrenite:

```bash
python -m http.server 8000
```

Zatim otvorite `http://localhost:8000`.

## Ispravke od 18. jula 2026.

- Ispravljen naziv Risk Radar JavaScript fajla: `assets/risk-radar.js`.
- Obnovljen `assets/script.js` za mobilnu navigaciju, animacije i kontakt formu.
- Ujednačeni meniji i podnožja na svim stranicama.
- Ispravljene neispravne, neprecizne i gramatički problematične formulacije.
- Uklonjeni stari duplikati Risk Radar skripte.
- Provereni svi lokalni linkovi, sidra i učitavanje resursa.
