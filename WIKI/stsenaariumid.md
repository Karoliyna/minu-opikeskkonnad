# Kasutusstsenaariumid

Stsenaarium kirjeldab kasutaja eesmärki ja samme, mida ta võiks lahenduse kasutamisel ette võtta. Kirjutage see oma persoonade ja uuringutulemuste põhjal.

## Näidisstsenaarium

**Persoona:** Markus (õpetlik väljamõeldud näide persoonade lehel).

**Olukord:** Markus soovib kodus matemaatika ülesannet alustada, aga ei mäleta, millises digikeskkonnas töö asub.

**Eesmärk:** leida matemaatika keskkond ja kontrollida, kas ülesandel on tähtaeg.

**Kasutusvoog:** Markus avab õpikeskuse → valib „Õppeained“ → valib „Matemaatika“ → avab lingi → naaseb õpikeskusse ja kontrollib ülesannete vaates tähtaega.

**Kavandamisjäreldus:** õppeaine link peab olema leitav aine nime järgi ning kasutaja peab saama ülesannete vaatesse tagasi liikuda.

See on näide, mitte kasutajauuringu tulemus. Teie loote oma persoonade põhjal vähemalt kolm stsenaariumi.

## Näidis: kontseptuaalne mudel

```mermaid
flowchart TD
    O["Õpilane"] -->|valib| A["Õppeaine"]
    A -->|sisaldab linki| D["Digikeskkond"]
    O -->|jälgib| K["Koolitöö"]
    K -->|kuulub| A
    K -->|võib sisaldada| T["Tähtaeg"]
```

Kasutage mudelit lähtepunktina. Pärast kasutajauuringut otsustage, milliseid seoseid teie prototüüp peab toetama. Põhjendage vähemalt üht valikut uuringu põhjal.

## Stsenaariumi mall

- **Persoona:**
- **Olukord:** millal/miks kasutaja rakenduse avab?
- **Eesmärk:** mida ta tahab lõpetada?
- **Sammud:** mida ta prototüübis teeb?
- **Võimalik takistus:** kus võib tekkida segadus?
- **Vajalik info või funktsioon:** mida lahendus peab näitama/tegema?
- **Õnnestumise tunnus:** mille järgi teame, et kasutaja saavutas eesmärgi?
- **Seos uuringutõendiga:** milline vajadus selle taga on?

## Teie ülesanne

1. Looge vähemalt kolm stsenaariumi, mis katavad erinevaid vajadusi.
2. Kirjeldage igas stsenaariumis üht kasutaja eesmärki.
3. Kontrollige, et vähemalt üks stsenaarium käsitleks õppeaine lingi leidmist ja üks koolitöö või tähtaja jälgimist.
4. Kasutage stsenaariume prototüübi kavandamisel ja hiljem kasutuskatse ülesannete koostamisel.
