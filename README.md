# CHT Drift Judge

Drift pontozó és bírói rendszer Assetto Corsához (Custom Shaders Patch). Ez a tároló csak a **kész programot** és a
**közös pályaterveket** tartalmazza, hogy a játékszerver le tudja tölteni őket a játékosok gépére. A program forrása nem
nyilvános.

- **Útmutató:** [UTMUTATO.md](UTMUTATO.md) · **Guide (English):** [GUIDE.md](GUIDE.md)
- **Licencszerződés:** [LICENC_SZERZODES.md](LICENC_SZERZODES.md) · [LICENSE_AGREEMENT.md](LICENSE_AGREEMENT.md)
- **Adatkezelés:** [ADATKEZELES.md](ADATKEZELES.md) · [PRIVACY.md](PRIVACY.md)

- `online/cht_drift_judge.lua` – a szerverről kapott program (CSP online script)
- `dist/` – a telepíthető app (szerver nélküli használathoz)
- `layouts/` – a közös pályatervek (a program innen tölti le őket)
- `logo/` – a CornerHuntersTeam logója (a csapaté; a HUD és a Discord-képek innen töltik be)

Szerver (`cfg/csp_extra_options.ini`; a `licence` sorba a vásárláskor kapott kulcs kerül):

```ini
[SCRIPT_1]
SCRIPT = 'https://raw.githubusercontent.com/martondavid04-design/cht-drift-judge-release/main/online/cht_drift_judge.lua'
licence = 'A-TE-LICENCKULCSOD'
```

© 2026 buberix · Minden jog fenntartva · Licenc: CornerHuntersTeam és az érvényes licenccel rendelkező közösségek – lásd
[LICENSE](LICENSE).
