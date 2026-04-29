# EnergieVision Tracker

Persoonlijke energie-tracker PWA voor gas & elektriciteit met tarieven, vaste kosten en maandelijkse overzichten.

## Functies

- ⚡ Elektriciteit + 🔥 Gas meterstanden bijhouden
- Variabele kosten (prijs/kWh, prijs/m³) + vaste maandelijkse kosten
- Dashboard per maand met totaalschatting
- Verbruikspreview bij het invoeren
- Optioneel maandbudget met voortgangsbalk
- Werkt offline (PWA)

## Installeren op GitHub Pages

### 1. Repository aanmaken

```bash
# Maak een nieuwe repo aan op GitHub, bv. "energie-tracker"
# Clone lokaal of upload via de GitHub website
```

### 2. Bestanden uploaden

Upload deze drie bestanden naar de root van je repository:
- `index.html`
- `manifest.json`
- `sw.js`

### 3. GitHub Pages activeren

1. Ga naar je repository → **Settings** → **Pages**
2. Source: **Deploy from a branch**
3. Branch: **main** / root
4. Klik **Save**

Na ~1 minuut is de app bereikbaar op:
`https://[jouw-gebruikersnaam].github.io/energie-tracker/`

### 4. Icoontjes toevoegen (optioneel maar netjes)

Maak twee vierkante icoontjes (je kan een simpele png maken via https://favicon.io):
- `icon-192.png` (192×192 px)
- `icon-512.png` (512×512 px)

Upload deze ook naar de repository.

### 5. App op je homescreen zetten

**Android (Chrome):**
1. Open de app-url in Chrome
2. Tik op de drie puntjes (⋮) rechtsboven
3. Kies **"Aan startscherm toevoegen"**

**iPhone (Safari):**
1. Open de app-url in Safari
2. Tik op het **Deel**-icoon (vierkantje met pijl omhoog)
3. Kies **"Zet op beginscherm"**

## Tarieven instellen

Ga naar **⚙ Instellingen** en vul je tarieven in van je EnergieVision contract:

| Veld | Wat invullen |
|------|--------------|
| Prijs per kWh | Je variabel elektriciteitstarief (incl. BTW) |
| Vaste kost elektriciteit | Abonnement + distributienettarief per maand |
| Prijs per m³ | Je variabel gastarief (incl. BTW) |
| Vaste kost gas | Abonnement + distributienettarief per maand |

## Hoe werkt de kostenberekening?

**Variabele kost** = verbruik (kWh of m³) × eenheidsprijs

**Vaste kost** = maandelijks vast bedrag, pro-rata berekend op basis van het aantal bijgehouden dagen in de maand

**Totaal** = variabele kost elektriciteit + variabele kost gas + vaste kosten

> Tip: voer je meterstanden minimaal 1× per maand in voor nauwkeurige resultaten.

## Data

Alle meterstanden worden lokaal opgeslagen in je browser (localStorage). Ze verlaten je toestel niet.
