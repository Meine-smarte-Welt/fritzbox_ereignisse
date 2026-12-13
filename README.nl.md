[🇩🇪 Deutsch](README.md) · [🇬🇧 English](README.en.md) · 🇳🇱 Nederlands · [🇫🇷 Français](README.fr.md) · [🇪🇸 Español](README.es.md)

[![Abonneren op YouTube](https://img.shields.io/badge/YouTube-Abonneren-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/@meinesmartewelt?sub_confirmation=1)
[![Facebook](https://img.shields.io/badge/Facebook-Volgen-1877F2?logo=facebook&logoColor=white)](https://www.facebook.com/meinesmartewelt)
[![Instagram](https://img.shields.io/badge/Instagram-Volgen-E4405F?logo=instagram&logoColor=white)](https://www.instagram.com/meinesmartewelt)
[![TikTok](https://img.shields.io/badge/TikTok-Volgen-000000?logo=tiktok&logoColor=white)](https://www.tiktok.com/@meinesmartewelt)
[![Blog](https://img.shields.io/badge/Blog-Lezen-3b6642)](https://meinesmartewelt.de)
[![Steunen](https://img.shields.io/badge/Steunen-Linktree-ed8c2a)](https://meinesmartewelt.de/linktree)

# FRITZ!Box Gebeurtenissen

Home Assistant-integratie die het **gebeurtenislogboek** van de FRITZ!Box ("Systeem → Gebeurtenissen") toont als sensor en dashboardkaart. Nieuwe meldingen kunnen ook naar het Notification Center worden gestuurd. Zusterintegratie van [FRITZ!Box Gesprekken](https://github.com/Meine-smarte-Welt/fritzbox_anrufe).

<p>
  <a href="https://my.home-assistant.io/redirect/hacs_repository/?owner=Meine-smarte-Welt&amp;repository=fritzbox_ereignisse&amp;category=integration"><img src="https://my.home-assistant.io/badges/hacs_repository.svg" alt="Repository openen in Home Assistant" height="32"></a>
</p>

![HACS](https://img.shields.io/badge/HACS-Custom-orange)

**Versie 1.1.1.** Teststatus: zie [Bekende beperkingen](#bekende-beperkingen). De Nederlandse, Franse en Spaanse teksten zijn automatisch vertaald; correcties zijn welkom. Het Notification Center is **experimenteel**, maar altijd actief en met een badge gemarkeerd (zie [EXPERIMENTELL.md](EXPERIMENTELL.md), Duits).

## Functies

- Sensor met alle logboekregels, categorieën zoals in de FRITZ!Box (telefonie, internetverbinding, USB-apparaten, WLAN, systeem)
- Dashboardkaart met tabbladen, zoekfunctie, zoom, `read_only` en instelbare kleuren
- Meldingen naar het Notification Center (schema 1), per meldingstype schakelbaar (experimenteel, maar actief)
- Versieweergave met melding van nieuwe GitHub-releases (controle elke 12 uur)
- Vijf talen: Duits, Engels, Nederlands, Frans, Spaans

## Vereisten

- Home Assistant 2025.8 of nieuwer
- In de FRITZ!Box: **Thuisnetwerk → Netwerk → Netwerkinstellingen → "Toegang voor toepassingen toestaan"** inschakelen
- Een FRITZ!Box-gebruiker met het recht **"FRITZ!Box-instellingen"** (Systeem → FRITZ!Box-gebruikers)

## Installatie

**HACS:** voeg de aangepaste repository `https://github.com/Meine-smarte-Welt/fritzbox_ereignisse` toe (categorie Integratie), download "FRITZ!Box Ereignisse" en herstart Home Assistant.

**Handmatig:** kopieer `custom_components/fritzbox_ereignisse` naar `<config>/custom_components/` en herstart Home Assistant.

## Instellen

Instellingen → Apparaten en diensten → Integratie toevoegen → "FRITZ!Box Ereignisse". Geef host, poort (standaard 49000), gebruikersnaam en wachtwoord op. Onder "Configureren" stel je de geschiedenisdiepte (aantal of dagen) en het Notification Center in.

## De kaart

De kaart wordt met de integratie meegeleverd en registreert zichzelf als Lovelace-resource (in YAML-modus voeg je de resource `/fritzbox_ereignisse_files/fritzbox-ereignisse-card.js` zelf toe als `module`).

```yaml
type: custom:fritzbox-ereignisse-card
entity: sensor.fritzbox_ereignisse_ereignisse
title: FRITZ!Box Ereignisse
max_rows: 15
default_tab: alle   # alle | telefonie | internet | usb | wlan | system | settings
show_search: true
read_only: false
zoom: 100
```

Tabbladen: Alle, de vijf categorieën en als laatste het tandwiel (instellingen). Elke categorie kun je in de grafische editor met `show_<categorie>` aan- en uitzetten; minstens één blijft zichtbaar. Een "↑" op het tandwiel toont een nieuwe versie.

## Kleuren

In het editorgedeelte "Farben" (kleurkiezer + tekstveld, "alle kleuren herstellen"). Toegestaan zijn hex, `rgb()`, `hsl()`, `var(--…)` en kleurnamen; al het andere wordt genegeerd.

| Sleutel | Effect |
|---|---|
| `color_tab_active` | actief tabblad |
| `color_row_icon` | alle regelpictogrammen (overschrijft de categoriekleuren) |
| `color_success` / `color_warning` / `color_error` / `color_info` | status (actueel / update of waarschuwing / fout / opmerking) |
| `color_icon_alle`, `_telefonie`, `_internet`, `_usb`, `_wlan`, `_system`, `_settings` | pictogramkleur per categorie |

## Services

Deze integratie biedt geen eigen services.

## Gebeurtenissen

`fritzbox_ereignisse_new_event` wordt afgevuurd zodra een nieuwe regel in het logboek verschijnt (payload: `entry_id`, `id`, `code`, `group`, `group_label`, `date`, `date_display`, `message`). Bij het eerste ophalen na het opstarten wordt bewust geen gebeurtenis afgevuurd. Voorbeeld: [`examples/automation_new_event.yaml`](examples/automation_new_event.yaml). Nieuw in 1.1.0: `id` is nu altijd uniek; het oorspronkelijke nummer van de FRITZ!Box staat in `code` (indien aanwezig).

## Sensoren

`sensor.fritzbox_ereignisse_ereignisse` (status = aantal regels). Attributen: `events`, `groups`, `source` (`query`, `xml` of `text`), `app` (versie, updatestatus) en `notification_center`. De grote attributen worden **niet** in de database vastgelegd (verhelpt de recorder-waarschuwing "state attributes exceed 16384 bytes"). `notification_center` verschijnt alleen met `experimental: true` als experimentele functies zijn ingeschakeld.

## Notification Center

> **Experimenteel.** Deze functie is altijd actief en gemarkeerd met de badge "Experimentell" (groen vinkje: werkt, rood kruisje: probleem). Er is geen hoofdschakelaar en geen kaartoptie `show_experimental` meer; opgeslagen waarden worden genegeerd. Of en wat er wordt verstuurd, stel je in onder Instellingen → Apparaten & services → FRITZ!Box Ereignisse → Configureren (stap "Experimentele functies") of in de kaart (tandwiel → Notification Center); standaard staat het aan. Zet vóór het uitschakelen de meldingen in het Notification Center uit; open meldingen worden niet gesloten. Details: [EXPERIMENTELL.md](EXPERIMENTELL.md) (in het Duits).

Is het Notification Center geïnstalleerd, dan stuurt de integratie meldingen volgens schema 1. Instelbaar onder "Configureren" en in de kaart (tandwiel → Notification Center, alleen beheerders).

| Meldingstype | Urgentie | Standaard |
|---|---|---|
| Verbinding met FRITZ!Box verbroken (wordt gesloten zodra ophalen weer lukt) | waarschuwing | aan |
| Gebeurtenissen: Systeem, Internetverbinding, USB-apparaten (één melding per nieuwe regel) | info | aan |
| Gebeurtenissen: Telefonie, WLAN | info | uit (veel regels) |

De urgentie van logboekregels is bewust "info", omdat de tekst alleen niet verraadt of een regel een probleem is. Zonder Notification Center gebeurt er niets; meldingen worden verstuurd zodra het is geïnstalleerd.

## Versieweergave en updatemelding

De versie staat op drie plaatsen: kaart → tandwiel → "App-versie", bovenaan de kaarteditor en in het dialoogvenster "Configureren". Bij het starten en daarna elke 12 uur vraagt de integratie `api.github.com` om de nieuwste versie. Een nieuwere versie wordt oranje gemarkeerd. Is GitHub onbereikbaar, dan staat er "Controle niet mogelijk"; al het andere werkt gewoon door.

## Instellingen

- **Geschiedenisdiepte:** aantal gebeurtenissen (20–500, standaard 100) of aantal dagen (1–90, standaard 30)
- **Experimentele functies:** Notification Center (hoofdschakelaar en één rij per meldingstype); altijd zichtbaar, met badge. In het tabblad Instellingen van de kaart staan ook feedback, wens, de lijst van experimentele functies en "Meine smarte Welt".

## Beveiliging

Schrijvende acties van de kaart (Notification Center-schakelaars, "Nu controleren") lopen via een WebSocket-actie die de backend alleen voor beheerders toestaat. Alle teksten in de kaart worden gemaskeerd, kleurwaarden gaan via een toegestane lijst. Diagnose bevat geen inloggegevens en geen meldingsteksten. De FRITZ!Box gebruikt een zelfondertekend certificaat; voor het HTTPS-ophalen van het logboek wordt dat daarom niet gecontroleerd (alleen lokaal netwerk).

## Feedback en privacy

- Feedback gaat naar `https://feedback.meinesmartewelt.de/`. Er wordt **alleen na jouw klik** op "Verzenden" verstuurd.
- Het groene vinkje stuurt project, versie, functiesleutel en de Home Assistant-versie. Het venster toont vooraf precies deze gegevens.
- Het rode kruisje, "Feedback geven" en "Wens voorstellen" openen de pagina in een venster. **De pop-up laadt feedback.meinesmartewelt.de pas na een klik.** Daar kun je tekst en afbeeldingen toevoegen.
- Er worden geen namen, entiteit-ID's, adressen of logboeken automatisch meegestuurd.
- Of je al feedback over een functie hebt gegeven, onthoudt Home Assistant in je gebruikersgegevens (`frontend/user_data`, sleutel `fritzbox_ereignisse_feedback`), alleen voor de huidige versie.
- Tickets en hulp: [meinesmartewelt.de/meine-tickets](https://meinesmartewelt.de/meine-tickets).

## Bekende beperkingen

- **Niet getest op een echte FRITZ!Box.** Alleen met gesimuleerde gegevens getest (XML-parser, vorm van het query.lua-antwoord, Notification Center-brug). Er is nog geen terugkoppeling van echte installaties van deze versie. Meld of issue #1 op jouw box is opgelost (FRITZ!OS-versie, attribuut `source` en debuglog; die bevat alleen typen en veldnamen, geen inhoud).
- Samenwerking met een echt Notification Center is niet gecontroleerd; daarom is de functie experimenteel (altijd actief, met badge).
- Issue #2 ("Custom element doesn't exist") kon niet worden nagebootst. De kaart wordt nu ook via een terugvaloptie geladen en is beveiligd tegen dubbel laden. Helpt dat niet: voeg de resource `/fritzbox_ereignisse_files/fritzbox-ereignisse-card.js` (type JavaScript-module) handmatig toe en herlaad met Ctrl+F5. Issue #3 (404 bij het laden van de kaart) had waarschijnlijk dezelfde oorzaak: 1.1.0 was eerst alleen een voorlopige versie, waardoor HACS 1.0.0 blijft aanbieden. Dit is niet bevestigd.
- Bij meerdere FRITZ!Boxen schakelt het tandwiel altijd de eerste vermelding.
- De kaart is met testgegevens in een headless Chrome doorlopen, maar niet in een echte Home Assistant.

## Probleemoplossing

- **Kaart niet gevonden:** zie hierboven (resource handmatig toevoegen, Ctrl+F5).
- **Geen regels:** zet debug-logging aan voor `custom_components.fritzbox_ereignisse` en controleer het attribuut `source`.
- **Nieuwe functie ontbreekt na de update:** herstart Home Assistant en wis daarna de browsercache.

## Bestandsintegriteit

Elk `.py`-, `.js`- en `.yaml`-bestand heeft op de eerste regel een SHA-256 van het bestand vanaf regel 2 (`tail -n +2 bestand.py | sha256sum`). Voor JSON-bestanden (geen opmerkingen) geldt deze tabel over het volledige bestand:

<!--HASHES-->
| Datei | SHA-256 |
|---|---|
| `custom_components/fritzbox_ereignisse/icons.json` | `67da9e1131e789f9c2ad831d81f8a524564790995018e9f99ec7b786ce2248ec` |
| `custom_components/fritzbox_ereignisse/manifest.json` | `bd8f4685113f825d7f0a90d8eda3a5e1f7606aeb3d57af367ae7f46bd9b0847d` |
| `custom_components/fritzbox_ereignisse/strings.json` | `8ba114c8521375312e86d8f04497c288b303ee441bb1031ab32093856c737602` |
| `custom_components/fritzbox_ereignisse/translations/de.json` | `8ba114c8521375312e86d8f04497c288b303ee441bb1031ab32093856c737602` |
| `custom_components/fritzbox_ereignisse/translations/en.json` | `2bad26c43155e0ea5f7e41801891efaf46cfc7cacc9b5c621557aee55040d293` |
| `custom_components/fritzbox_ereignisse/translations/es.json` | `fea129eb98384924ef83a722b3c064e6dad7095b618ff38bac5fbc53f3ae37f3` |
| `custom_components/fritzbox_ereignisse/translations/fr.json` | `bbfe759afc4f6fa56cf8e0522282893d27aa5002b17ca96ea30f9d83a912ff89` |
| `custom_components/fritzbox_ereignisse/translations/nl.json` | `c0bf0aaf20116bb0d7986a1c16cc04d15b41e7e667de6605def6aea4681830eb` |
| `hacs.json` | `2fd69f483cbef3d0ddf94ed48b9e44b61002e02f266481c400c61bd8b1752890` |
<!--/HASHES-->

## Versiegeschiedenis

Zie [docs/VERSIONSHISTORIE.md](docs/VERSIONSHISTORIE.md) (Duits) en de [releases](https://github.com/Meine-smarte-Welt/fritzbox_ereignisse/releases).

## Licentie

MIT, zie [LICENSE](LICENSE).
