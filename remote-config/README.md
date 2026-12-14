# Remote Config

Schalter, die Apps beim Start lesen — ohne App-Update. Geschrieben vom RevCockpit (Tab „Remote-Config“) oder per Terminal. Nur der Repo-Eigentümer kann sie ändern; lesen muss sie jeder können, weil die App ohne Anmeldung abruft. Sie enthalten keine Preise, Schlüssel oder Nutzerdaten.

| Datei | App | Schlüssel | Werte |
|---|---|---|---|
| `dayplan.json` | DayPlan | `paywallOffer` | `standard` · `lifetimeFocus` |
| `padeltracker.json` | Padel Score Tracker | `paywallOffer` | `standard` · `lifetimeFocus` |
| `runarc.json` | RunArc | `paywallOffer` | `standard` · `lifetimeFocus` · `yearlyFocus` (ab 1.11.1) |
| `stretchzen.json` | StretchZen | `paywallOffer` | `standard` · `lifetimeFocus` |
| `spendra-android.json` | Spendra (Android) | `paywallOffer` | `standard` · `lifetimeFocus` |
| `spendra.json` | Budget & Bill Planner: Spendra (iOS, ab 1.3.0) | `paywallOffer` | `standard` · `lifetimeFocus` |
| `tyempo.json` | Tyempo (iOS, ab 1.3.0) | `paywallOffer`, `paywallProducts` | `standard` · `yearlyFocus`; Produkt-Tausch `{"tyempo_premium_1m": "tyempo_premium_1m_199"}` |
| `velona.json` | Velona (iOS, ab 1.4.0) | `paywallVariant`, `paywallCampaign` (`eventChallenge` reserviert) | `b4` · `b3`; Aktion `auto` (Kalender, Jahresabo) · `autoLifetime` · `off` · Objekt `{id, theme, start, end, offer}` |
| `dailyquotes.json` | Motivation: Daily Stoic Quotes (iOS, ab 1.3) | `ads` | Werbung für Gratis-Nutzer; fehlt die Datei/der Schlüssel → keine Werbung. `enabled:false` = Not-Aus. `guard` kann nur verschärfen |
| `dailyquotes-android.json` | DailyQuotes (Android) | `ads` | wie iOS, zusätzlich Interstitial nach Teilen an; `testModeVersionCodes` erzwingt Test-Anzeigen für interne Builds |
| `shiftdock-android.json` | ShiftDock (Android, com.darianhanci.shiftplanner, ab 1.4 / versionCode 3) | `ads` | Werbung für Gratis-Nutzer: Kalender-Banner + Interstitial nach Plan-Handlung, Schonfrist 0, Klickschutz 30/60; fehlt Datei/Schlüssel → keine Werbung, `enabled:false` = Not-Aus; `testModeVersionCodes` nur während des internen Tests |
| `runarc-android.json` | RunArc (Android, ab 1.12.0 / versionCode 3) | `paywallOffer`, `ads` | Paywall-Variante wie iOS (`yearlyFocus`); Werbung für Gratis-Nutzer mit Interstitial nach gespeichertem Lauf an, Schonfrist 0, Klickschutz 30/60; fehlt Datei/Schlüssel → keine Werbung, `enabled:false` = Not-Aus; `testModeVersionCodes` nur während des internen Tests |
| `tyempo-android.json` | Tyempo (Android, com.darianhanci.tyempo, ab 1.3.0 / versionCode 5) | `ads` | Werbung für Gratis-Nutzer: Banner Heute + Verlauf, native Karte Statistik, Interstitial nach dem Ausstempeln (ab der 3. Handlung, ≥ 5 Min., max. 2/Tag); Schonfrist 3 Tage neu / 1 Tag Bestand, Klickschutz 30/60; fehlt Datei/Schlüssel → keine Werbung, `enabled:false` = Not-Aus; `testModeVersionCodes` nur während des internen Tests (nach Freigabe leeren) |

## `paywallProducts` — Preisstufen tauschen

Optional, ab Apps mit Preistausch (Tyempo 1.3.0): `{ "<Standard-Produkt-ID>": "<Ersatz-Produkt-ID>" }`.
Die App zeigt im Tarif statt des Standard-Produkts das Ersatzprodukt — Aufbau und Texte der Paywall
bleiben gleich. Kann sie es nicht laden, nimmt sie das Standard-Produkt. Fehlt der Schlüssel, wird nichts getauscht.

## `paywallCampaign` — Aktion (Velona ab 1.4.0)

`"auto"` (oder Schlüssel fehlt): eingebauter Kalender (Weihnachten 18.–26.12., Neujahr 27.12.–7.1.), beworben das
Jahresabo `velona_yearly_promo`, ersatzweise Lebenslang. `"autoLifetime"`: Kalender mit Lebenslang. `"off"` oder `null`:
keine Aktion. Eigene Aktion: `{"id": "bf-2027", "theme": "blackFriday", "start": "2027-11-26T00:00:00Z",
"end": "2027-11-30T00:00:00Z", "offer": "lifetime"}` (Themes `blackFriday` · `christmas` · `newYear` · `summer` ·
`birthday` · `default`). Die App zeigt eine Aktion nur, wenn StoreKit den gesenkten Preis belegt (≥ 10 % unter dem
zuletzt gesehenen Normalpreis); Prozent und Preise kommen nie aus dieser Datei.
