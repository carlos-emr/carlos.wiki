# Why does my colleague see different menu labels?

[Home](Home) / [All topics](Contents) / [Getting started](Getting-started)

The sign-in page can tell you a lot before you type. On the same CARLOS installation, the same practice account saw **Sign in** in one browser and **Ouvrir une session** in another. We changed the preferred language of the browser profile.

## Where to look first

Use the clinic address in a new browser session. Check the words above the sign-in boxes, then compare the top row of the schedule. The order of preferred languages matters. CARLOS uses a matching language bundle when available. Some labels remain in English.

| Browser preference we tried | Schedule | Search | Report |
|---|---|---|---|
| English, Canada | Schedule | Search | Report |
| French, Canada | Voir l'horaire | Recherche | Rapports |
| Spanish | Vista de agenda | Buscar | Reporte |
| Polish | Kalendarz | Szukaj | Raport |
| Portuguese, Brazil | Consulta | Procurar | Report |

Here are the same day and buttons in the English and French profiles.

![English menu and date controls on Thursday 17 December](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-browser-language-topen.png)

![French menu and date controls for the same Thursday](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-browser-language-topfr.png)

The language recorded for a person on the [Master Record](Master-Record-fields) belongs to that record. Leave it alone when you want to change your own view.

## Find Patient Search in another language

The Spanish profile displayed **Entrar**. After sign-in, look for **Buscar** above the date.

![Entrar on the Spanish sign-in page](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-browser-language-languagees.png)

![Buscar beside the Spanish schedule label](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-browser-language-topes.png)

![Buscar and Agregar Pacientes heading above the Spanish search form](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-browser-language-searches.png)

The Polish profile displayed **Zapisz** in the heading on this build. **Szukaj** opened the patient search.

![Sign-in page as rendered in the Polish browser profile](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-browser-language-languagepl.png)

![Szukaj above the schedule](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-browser-language-toppl.png)

![The Polish search form with name selected](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-browser-language-searchpl.png)

In Brazilian Portuguese, look for **Procurar**. The search heading was **Pesquisa de pacientes**.

![Login heading in the Brazilian Portuguese profile](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-browser-language-languagept.png)

![The Portuguese menu above the schedule](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-browser-language-toppt.png)

![Pesquisa de pacientes above the empty search box](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-browser-language-searchpt.png)

## If the screen is only partly translated

Write down the page, browser language and exact label. In our French profile **Programs** stayed in English. Verify the date hint on the current screen before entering a date. A translated hint alone doesn’t establish which formats a search accepts.

[Report an unexpected label](Tip-build-number) · [Follow the label into the source](Developer-label-check)

[Find the same Search button in English and French](Demo-language) · [Which keys open which window on the schedule?](Keyboard-on-schedule) · [Which settings change my own view?](Personal-or-clinic)
