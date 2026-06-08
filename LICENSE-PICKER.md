# License Picker

Beantwoord van boven naar beneden.

## 1. Wil je dat anderen je code mogen gebruiken?

Nee:

- Maak je repo private, of
- Gebruik een proprietary notice. Zie [`licenses/Proprietary.md`](licenses/Proprietary.md).

Ja:

- Ga naar stap 2.

## 2. Wil je dat anderen je code ook commercieel mogen gebruiken?

Ja:

- Bijna alle bekende open-source licenses laten commercieel gebruik toe.
- Ga naar stap 3.

Nee:

- Dan zoek je waarschijnlijk geen standaard open-source license.
- Veel "non-commercial" licenses zijn niet OSI-open-source.

## 3. Moeten afgeleide werken ook open-source blijven?

Nee:

- Kies **MIT** of **Apache-2.0**.

Ja:

- Ga naar stap 4.

## 4. Gaat het om software die mensen kunnen hosten als webapp of SaaS?

Ja:

- Kies **AGPL-3.0** als je wil dat servergebruik ook broncodeverplichtingen activeert.

Nee:

- Kies **GPL-3.0**.

## 5. Is het een library?

Ja:

- Kies **MIT** of **Apache-2.0** voor maximale adoptie.
- Kies **LGPL-3.0** als verbeteringen aan de library open moeten blijven.
- Kies **MPL-2.0** als je file-level copyleft wil.

Nee:

- Kies volgens je hoofdprioriteit:
  - Simpel en vrij: **MIT**
  - Professioneel en patentbewust: **Apache-2.0**
  - Open-source afdwingen: **GPL-3.0**
  - SaaS-wijzigingen afdwingen: **AGPL-3.0**

## Mijn Default

Voor de meeste GitHub repos:

```text
MIT
```

Voor serieuzere packages, SDK's, AI tools, platformcode of bedrijfsmatig gebruik:

```text
Apache-2.0
```
