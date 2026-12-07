

# Osobní stránka

Osobní webová stránka představuje přehled mých projektů (včetně webových stránek a hry v Unity), dovedností a základních informací. Web je postavený na sémantickém HTML (`index.html`) a vlastních kaskádových stylech (`css/style.css`) s responzivním rozložením, podporou přístupnosti a automatickým nasazováním přes GitHub Actions na GitHub Pages.

**Nasazená verze:** [https://annnicka.github.io/osobni-stranka/](https://annnicka.github.io/osobni-stranka/)

## Media rules

| Pravidlo | Co se mění, proč a jak funguje v emulaci DevTools |
|---|---|
| `min-width: 40em`, `60em`, `80em` | Rozvržení se přizpůsobuje šířce okna: na telefonu je vše pod sebou, na větším displeji se projekty řadí do sloupců a písmo roste. V DevTools (Device Toolbar) se změna projeví při změně šířky okna/emulovaného zařízení přes tyto breakpointy. |
| `prefers-color-scheme: dark` | Stránka přepne na tmavé barvy, když to má uživatel v systému, protože tmavé pozadí šetří oči. V DevTools se testuje v záložce *Rendering* přes volbu *Emulate CSS media feature prefers-color-scheme*. |
| `prefers-contrast: more` | Text je černý na bílém, okraje jsou silnější a odkazy podtržené, aby byl obsah co nejlépe čitelný. V DevTools se testuje v záložce *Rendering* přes *Emulate CSS media feature prefers-contrast*. |
| `prefers-reduced-motion: reduce` | Vypnou se animace, přechody a plynulé rolování, protože pohyb může někomu dělat potíže. V DevTools se testuje v záložce *Rendering* přes *Emulate CSS media feature prefers-reduced-motion*. |
| `prefers-reduced-transparency: reduce` | Poloprůhledné karty se nahradí plnou barvou, aby byl text jasně čitelný. V DevTools se projeví při emulaci omezené průhlednosti v nastavení zobrazení/emulace. |
| `forced-colors: active` | Používají se systémové barvy a okraje, protože při vysokém kontrastu ve Windows mizí stíny a vlastní barvy. V DevTools se testuje v záložce *Rendering* přes *Emulate CSS media feature forced-colors*. |
| tmavý režim a vyšší kontrast zároveň | Bílý text na černém pozadí s bílými okraji, aby kombinace obou nastavení dávala nejlepší čitelnost. V DevTools se otestuje současným zapnutím emulace tmavého režimu a vyššího kontrastu v záložce *Rendering*. |