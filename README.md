# Osobní stránka

Jednoduchá osobní webová stránka vytvořená jako školní projekt (HTML, CSS, přístupnost, Git).

## Spuštění
Otevřete soubor `index.html` v prohlížeči.

## Media rules

| Pravidlo | Co se mění a proč |
|---|---|
| `min-width: 40em`, `60em`, `80em` | Rozvržení se přizpůsobuje šířce okna: na telefonu je vše pod sebou, na větším displeji se navigace skládá do řádku a projekty do sloupců, aby byl obsah čitelný bez vodorovného posuvu. |
| `prefers-color-scheme: dark` | Stránka přepne na tmavé barvy, když to má uživatel nastavené v systému, protože tmavé pozadí může být pohodlnější pro oči. |
| `prefers-contrast: more` | Barvy mají vyšší kontrast, okraje jsou výraznější a odkazy zřetelněji podtržené, aby byl text lépe čitelný. |
| `prefers-reduced-motion: reduce` | Vypnou se animace, přechody a plynulé rolování, protože pohyb může některým uživatelům dělat potíže. |
| `prefers-reduced-transparency: reduce` | Poloprůhledná pozadí a rozostření se nahradí plnou barvou, aby text neztrácel čitelnost. |
| `forced-colors: active` | Při vynucených barvách (vysoký kontrast ve Windows) se použijí systémové barvy a viditelné okraje, aby zůstaly zřetelné karty, odkazy i fokus. |
| `prefers-color-scheme: dark` + `prefers-contrast: more` | Při kombinaci tmavého režimu a vyššího kontrastu se použije černobílé schéma s výraznými barvami fokusu pro maximální čitelnost. |
