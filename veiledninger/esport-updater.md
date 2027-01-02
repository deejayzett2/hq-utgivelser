# E-Sport Updater

Holder spillene på e-sportklubbens PC-er oppdatert, styrt fra én admin-PC. By Nes IT-Hjelper.

[← Alle veiledninger](README.md)

- **E-Sport Updater Admin** viser alle PC-ene, installerte spill, oppdateringer, kontoer og jobber. Kjører på Windows og Mac. Det er admin-programmet som installeres og oppdateres med HQ Launcher.
- **E-Sport Updater Klient** kjører som Windows-tjeneste på hver spill-PC, også når ingen er logget på. Den finner spill fra **Steam**, **Epic Games** og **Battle.net**, sjekker etter oppdateringer og oppdaterer, installerer og avinstallerer. Klientene oppdateres fra admin.

## Hva den kan
| | Finne | Sjekke oppdatering | Oppdatere / installere | Avinstallere |
|---|---|---|---|---|
| Steam | ✅ | ✅ | ✅ SteamCMD | ✅ |
| Epic | ✅ | ⚠️ Legendary | ⚠️ Legendary (uoffisiell) | ⚠️ |
| Battle.net | ✅ | ❌ (vises som «Oppdaterer seg selv») | ⚠️ «Start Battle.net»: appen oppdaterer selv | ❌ |
| NVIDIA-driver | ✅ | ✅ | ✅ (bare når nyere finnes) | – |
| Programmer | ✅ Chocolatey | ✅ | ✅ | ✅ |

PC-en startes aldri på nytt automatisk. Admin sier fra når en omstart trengs, og kan starte PC-en på nytt.

## Installere
Klientene installeres med `install-windows.ps1` fra pakken (`-Rolle Klient` med felles token og lisensnøkkel), som ber selv om administratorrettigheter. Token og nøkkel er hemmelige: kjør helst installasjonen med Action1 eller et annet verktøy for utrulling, så de ikke blir liggende i kommandohistorikken på PC-en. Skriptet installerer SteamCMD, Legendary og tjenesten, og åpner brannmuren for TCP 47820 og UDP 47821. Med Action1 brukes `action1-install.ps1`. «Åpne mappe» i HQ Launcher viser pakkemappa.

## Admin
Utseendet er nytt fra versjon 0.2.0b. Menyen til venstre har fem sider:

| Side | Hva du gjør der |
|---|---|
| **Oversikt** | Ser hvor mange PC-er som er klare til spill, hva du bør gjøre nå, og hva som pågår |
| **PC-er** | Finner og legger til PC-er. Klikk på et kort for å åpne PC-en |
| **Oppdateringer** | Ser alt som er utdatert eller feilet, samlet per PC |
| **Kontoer** | Styrer Steam og Epic på alle PC-ene, og importerer fra Excel |
| **Innstillinger** | Lisens, oppdatering av klientene, eksport og import, standard-token og oppstart |

### Hva statusen betyr
| Status | Betyr | Gjør dette |
|---|---|---|
| **Klar til spill** | Alt er bekreftet oppdatert siste døgn | Ingenting |
| **Må oppdateres** | Det finnes en nyere versjon av noe | Trykk «Oppdater» når ingen spiller |
| **Må sjekkes** | Noe er ikke bekreftet siste døgn | Trykk «Sjekk nå» |
| **Trenger hjelp** | Noe feilet | Åpne PC-en og les årsaken |
| **Jobber nå** | PC-en sjekker, laster ned eller installerer | Vent |
| **Frakoblet** | Admin får ikke kontakt | Slå på PC-en |

### Oppdatere alle PC-ene
1. Trykk **Sjekk alle** på Oversikt.
2. Følg listen «Dette bør du gjøre nå» ovenfra og ned.
3. Trykk **Oppdater alt** når ingen spiller. Skjermen kan bli svart mens driveren installeres.

### Funksjonene
- **Finn nye PC-er** (PC-er): finner klientene på nettverket. Fingerprint må bekreftes for hver PC.
- **Legg til for hånd** (PC-er): navn, `vert:port`, token og fingerprint. «Hent fingerprint» viser den: sammenlign med `"E-Sport Updater Klient.exe" status` på PC-en.
- **Spill** (fane per PC): oppdater, avinstaller og installer nye spill (Steam appid / Epic AppName). «Velg mappe …» viser diskene med ledig plass. **Reparer** kontrollerer alle filene i et spill. Den ligger under «…» på spillet.
- **Bekreftet oppdatering:** etter hver oppdatering sjekker PC-en på nytt. Er noe fortsatt gammelt, prøves det én gang til. Hjelper ikke det, vises en feil med årsaken. Krever klient 0.2.0b.
- **Nye forsøk:** en Steam- eller Epic-oppdatering som feiler, prøves opptil tre ganger, og filene kontrolleres fra andre forsøk. Feil innlogging, full disk og «eier ikke spillet» prøves ikke på nytt.
- **Spillkontoer** (fane per PC): Steam-brukernavn og passord per PC eller på alle samtidig. Epic: **Klubbkonto** (admin logger inn én gang) eller **Egen konto** per PC.
- **Kontoer** (siden i menyen): alle PC-er med konto og status. Steam Guard-kode skrives rett i listen.
- **Importer fra Excel** (malen lagres med **Last ned mal**): én rad per PC med Steam, Epic, Battle.net, Riot og Windows-bruker. Arket «Andre kontoer» tar andre tjenester.
  - Nye Steam-kontoer sendes til PC-ene og testes én om gangen, så Steam ikke sperrer.
  - PC-er med egen Epic-konto i arket logges inn én etter én. «Hopp over» går til neste. Admin sier fra hvis nettleseren var logget inn med en annen e-post enn den i arket.
  - Passord for alt annet enn Steam lagres bare kryptert i admin, og vises under **Passord** per PC på samme side (Vis og Kopier).
- **Programmer og driver** (fane per PC): oppdater NVIDIA-driveren, og installer, oppdater og avinstaller programmer med Chocolatey, på én PC eller alle.
- **Windows-brukere** (fane per PC): se, opprett, gi nytt navn, aktiver/deaktiver, gjør til administrator og slett lokale brukere. Ny bruker og nytt passord kan sendes til flere PC-er samtidig.
  - Passord kan ikke leses, bare erstattes, og lagres ikke i admin. Passordet til en Microsoft-konto endres hos Microsoft.
  - Den siste aktive administratoren kan ikke fjernes eller deaktiveres, systemkontoer kan ikke endres, og en bruker som er logget på, må logges av før den kan slettes. Brukerens filer slettes bare når du krysser av for det.
- **Bakgrunn og låseskjerm** (samme fane): sett bilde på én eller flere PC-er. Bakgrunnen gjelder alle eller valgte brukere. Den som er logget på, får den med en gang, andre ved neste innlogging. Låseskjermen gjelder hele PC-en, og brukerne kan ikke bytte den før du trykker «Fjern låseskjermbilde».
- **Automatikk** (fane per PC): sjekkintervall og automatisk oppdatering i et tidsvindu (standard 03–07). «Lagre på alle tilkoblede PC-er …» bruker det samme overalt.
- **Oppdater klientene** (Innstillinger): admin henter den nye klienten selv, fra sin egen mappe eller fra nettet, og kontrollerer signaturen.
- **Eksporter/Importer** (Innstillinger): PC-liste, fingerprints og valgfritt tokens, kryptert med passord.
- **Oppstart** (Innstillinger): start admin minimert når du logger inn.

## PC-er utenfor klubben
Bruk helst **VPN** (WireGuard eller Tailscale), så virker det som på klubbnettet. Med port forwarding: videresend TCP 47820 og begrens til kjente IP-adresser i ruteren.

## Kjent
- **Battle.net** har ingen kommandolinje. «Start Battle.net» starter appen for den som er logget på Windows, og den oppdaterer selv når «Hold spillene mine oppdatert» er på. Virker ikke når ingen er logget på.
- **Steam Guard:** åpne PC-en → Spillkontoer → Steam → *Test innlogging*. Med kontoens `shared_secret` lager PC-ene koden selv.
- **Epic** bruker Legendary, som er uoffisielt.
- **Windows-brukere, bakgrunn og låseskjerm** krever versjon 0.1.29b eller nyere på både admin og klient. Oppdater klientene under Innstillinger først.
- **Låseskjermbilde** virker kanskje ikke på Windows Home.
- Det sjekkes ikke om noen spiller mens det oppdateres. Bruk tidsvinduet.

## Lisens
Én nøkkel per klubb. Admin og hver klient-PC bruker én maskinplass hver (1 admin + 3 klienter = 4 plasser).
- Admin: **Innstillinger** → **Lisens** → lim inn nøkkelen → *Aktiver*, eller bruk «Lisens» i HQ Launcher. *Send lisens til … tilkoblede PC-er* legger samme nøkkel på klientene.
- **Uten lisens** kan admin bare se PC-ene, og klientene tar ikke imot jobber.

Kjøp lisens på [ithjelper.no](https://ithjelper.no).
