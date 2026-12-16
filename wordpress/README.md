# Paaltools in WordPress plaatsen

De app blijft draaien op **https://tools.palen.info** en wordt in een WordPress-pagina ingesloten met een iframe.
Zo botst de app niet met het WordPress-thema en komt elke nieuwe app-versie vanzelf ook op de WordPress-pagina.

## Installatie (5 minuten)

1. Maak in WordPress een nieuwe pagina, bv. *Paaltools*. Kies bij voorkeur een paginasjabloon **zonder zijbalk** of **volledige breedte**.
2. Voeg een blok **Aangepaste HTML** (*Custom HTML*) toe.
3. Plak de volledige inhoud van [`snippet.html`](snippet.html) in het blok (in WordPress 7 in het HTML-paneel; het script mag ook in het JavaScript-paneel).
4. Klik op **Voorbeeld** en daarna op **Publiceren**.

De hoogte van het venster past zich automatisch aan de inhoud aan; er komt geen tweede schuifbalk.

### Instellingen in de snippet

| Wat | Waar | Standaard |
|---|---|---|
| Direct een tool openen | `src="https://tools.palen.info/#grout"` (ook `#maatvoering`, `#melding`, `#gef`, `#overzicht`) | startpagina |
| Maximale breedte | `max-width:1100px` in de buitenste `div` | 1100 px |
| Vaste kopbalk van het thema | `data-kop="0"`: zet hier de hoogte in px van een vaste (sticky) WordPress-kopbalk, bv. `data-kop="80"` | 0 |

## Wat werkt in de ingesloten versie

| Functie | Ingesloten | Toelichting |
|---|---|---|
| Rekenen, tekening, GEF laden, Multiple GEF, A3-afdruk | ja | |
| Plaatje opslaan (download) | ja | |
| Kopiëren naar klembord | ja | via `allow="clipboard-write"` |
| Delen via het deelmenu (telefoon) | ja | via `allow="web-share"` |
| Foto maken bij een afwijkingsmelding | ja | camera via de bestandskiezer |
| GPS-locatie bij een melding | ja | via `allow="geolocation"`; de bezoeker krijgt een toestemmingsvraag |
| PDOK-achtergrond (Multiple GEF) | ja | |
| Op beginscherm zetten | nee | de uitleg is verborgen; gebruik **Volledig scherm** |

**Let op:**

- Ingevulde waarden worden per browser bewaard, maar los van de app op tools.palen.info. Safari kan bewaarde waarden van een ingesloten app na een week zonder bezoek wissen.
- Multiple GEF verschijnt alleen als het venster minstens 900 px breed is. Gebruik daarvoor een pagina met volledige breedte.
- Rechtsboven in de app staat de knop **Volledig scherm**: die opent de huidige tool los in een nieuw tabblad (handig op de telefoon en om de app op het beginscherm te zetten).

## Als het niet werkt

| Probleem | Oorzaak en oplossing |
|---|---|
| Het blok blijft leeg of het script verdwijnt na opslaan | Je account mist het recht *unfiltered_html* (bv. rol Bijdrager/Auteur of een multisite). Laat een beheerder het blok plaatsen. |
| WordPress.com | Iframes en scripts werken alleen op een abonnement waarop plugins zijn toegestaan (Business of hoger). |
| Grijs vak "Deze inhoud is geblokkeerd" | De WordPress-site heeft een eigen Content-Security-Policy. Voeg `https://tools.palen.info` toe aan `frame-src` (bij de host, beveiligingsplugin of CDN). |
| Venster blijft 900 px hoog, met eigen schuifbalk | Het script uit de snippet ontbreekt of is weggefilterd (bv. door een optimalisatieplugin die scripts uitstelt). De app werkt dan wel, maar met vaste hoogte. Zet het script in een uitzonderingenlijst. |
| GPS werkt niet | Het `allow`-attribuut is weggehaald of de site stuurt een `Permissions-Policy`-header die geolocation verbiedt. |

## Technisch

- De app merkt dat hij in een iframe staat en stuurt zijn hoogte met `postMessage` (`gg-paaltools-hoogte`) naar de pagina.
  De snippet stuurt terug welk deel van het venster zichtbaar is (`gg-paaltools-viewport`), zodat dialogen en invoerbalken in beeld komen.
  De snippet accepteert alleen berichten van de herkomst van de `src` (tools.palen.info).
- Bij wisselen van tool schuift de pagina terug naar de bovenkant van de app.
- Netlify stuurt `Content-Security-Policy: frame-ancestors *` (zie `netlify.toml`). Wil je insluiten alleen op eigen sites toestaan, vervang `*` door de domeinen.
