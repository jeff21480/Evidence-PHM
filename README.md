# Natankováno – evidence pohonných hmot

Webová aplikace pro evidenci tankování PHM do firemních strojů.

## Funkce
- Firma a libovolný počet pojmenovaných strojů (motohodiny nebo kilometry)
- Zápis tankování: datum, čas, palivo, litry, stav počítadla, poznámka
- Zmocněný pracovník, podpis prstem a potvrzení zápisu
- Výpisy denní / měsíční / roční, filtr podle stroje, výpočet spotřeby
- Export do PDF, Excelu (.xlsx) a CSV

## Spuštění
Aplikace je jeden soubor `index.html`. Sdílená data, ukládání a stahování souborů
teď zajišťuje hosting na claude.ai (artefakt „Natankováno – evidence PHM“).
Pro samostatný provoz (např. GitHub Pages) je potřeba napojit vlastní databázi
(Firebase, Supabase apod.).
