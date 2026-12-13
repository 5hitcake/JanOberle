# Asgard · El legado de Odín

Website für Asgard (Humberto 1° 475, San Telmo). Statisches HTML, gehostet über GitHub Pages.
Gepflegt von Jota Labs (Jan Oberle). Sprachen: ES (Standard), EN (`?lang=en`), PT (`?lang=pt`).

## Domain verbinden (ellegadodeodin.com, registriert bei DonWeb auf Leonardo)

In DonWeb → Dominio → Zona DNS diese Einträge setzen (bestehende A-Einträge für `@` und `www` vorher löschen):

| Typ | Name | Wert |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| AAAA | @ | 2606:50c0:8000::153 |
| AAAA | @ | 2606:50c0:8001::153 |
| AAAA | @ | 2606:50c0:8002::153 |
| AAAA | @ | 2606:50c0:8003::153 |
| CNAME | www | 5hitcake.github.io |

Danach im Repo eine Datei `CNAME` mit dem Inhalt `ellegadodeodin.com` anlegen und unter
Settings → Pages „Enforce HTTPS“ aktivieren, sobald das Zertifikat bereit ist.

## Pflege
- Shops: `index.html`, Abschnitt `id="tienda"`, Bilder in `shops/`
- Übersetzungen: Objekt `const I = {...}` im Sprach-Script (Schlüssel = spanischer Originaltext)
- Neue Bilder als `.webp`, max. ca. 1600 px breit
