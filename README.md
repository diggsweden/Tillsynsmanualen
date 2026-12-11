# Tillsynsmanualen

Projektet är inte under aktiv förvaltning.

Version 2.2.19

## Kodformaterare

Koden använder sig av [Prettier](https://prettier.io/) där specifika formateringsinställningar sätts i [.prettierrc](.prettierrc).

För att kunna nyttja Prettier och formatera koden krävs att npm finns installerat på den lokala maskinen och är nåbar genom `npm`.

Installera projektets dependencies, inklusive prettier, genom `npm install`.

För att formatera koden direkt genom VS Code ska pluginet [Prettier - Code formatter](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) installeras. Det förutsätter att följande inställning finns i VS Code `settings.json`

```json
{
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.formatOnSave": true
}
```

### Kommandon för formatering och validering

|                        | Formatera                                   | Validera                                    |
| ---------------------- | ------------------------------------------- | ------------------------------------------- |
| Alla Filer             | `npm run format`                            | `npm run validate`                          |
| En Fil                 | `npx prettier --write path/till/fil.js`     | `npx prettier --check path/till/fil.js`     |
| Filer under en katalog | `npx prettier --write path/till/katalog/**` | `npx prettier --check path/till/katalog/**` |

## Licens

Diggs egen kod licensieras under [EUPL 1.2](https://eupl.eu/1.2/sv/).
Diggs eget material som inte är kod, till exempel manualens texter och dokumentation, tillgängliggörs under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/deed.sv).

Logotyper, varumärken och andra kännetecken omfattas inte av CC0. Tredjepartsmaterial, till exempel skärmbilder av andra produkter och [QR-kodgeneratorn](js/view/QRCodeGenerator.js) som bygger på [QRCode.js (MIT)](https://github.com/davidshimjs/qrcodejs/blob/master/LICENSE), omfattas av respektive rättighetshavares villkor.
