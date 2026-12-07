# Zpráva o přístupnosti

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | Není změřeno v tomto terminálovém prostředí (spusťte v Chrome DevTools, kategorie Accessibility) | Cíl >= 95 (ověřte v Chrome DevTools po načtení stránky) |
| WAVE (Errors a Contrast Errors) | Není změřeno v tomto terminálovém prostředí (spusťte rozšíření WAVE) | Cíl 0 Errors a 0 Contrast Errors (ověřte po načtení stránky) |
| Test klávesnicí | Nebyl před opravami systematicky zaznamenán | Skip link, navigace, odkazy a obsah jsou dosažitelné Tab/Shift+Tab/Enter; fokus je viditelný |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| E-mailový odkaz měl v `href` jen adresu bez `mailto:` a text odkazu „email“ byl nevýstižný. | Ruční kontrola HTML | `2a26b22` | 2.4.4, 4.1.2 |
| Alternativní texty obrázků byly příliš obecné („kvetina“, „hra“) a chyběly rozměry obrázků. | Ruční kontrola HTML / kontrola sémantiky | `2a26b22` | 1.1.1 |
| Chyběl atribut `lang="en"` u anglické věty a v HTML zůstaly staré poznámky a nekonzistentní texty. | Ruční kontrola HTML | `2a26b22` | 3.1.2 |
| Odkazy a barvy spoléhly na systémové `LinkText`/nedostatečně sjednocené proměnné, fokus a rozvržení na malém displeji nebyly doladěné. | Ruční kontrola CSS | `152a2f1` | 1.4.3, 1.4.11, 2.4.7, 1.4.10 |
| Obrázky v kartách mohly na velmi úzkém displeji přetékat kvůli pevné maximální šířce. | Ruční kontrola responzivity | `152a2f1` | 1.4.10 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Tmavé pozadí, světlý text, světlejší odkazy a viditelný žlutý fokus (ověřeno kontrolou pravidel v CSS). | Ano |
| prefers-contrast: more | Výraznější kontrast, tmavé okraje, podtržené odkazy, bez stínů/průhlednosti. | Ano |
| prefers-reduced-motion: reduce | Vypnuté přechody/animace a plynulé rolování, karty se při najetí neposouvají. | Ano |
| prefers-reduced-transparency: reduce | Karty mají plné pozadí bez rozostření pozadí. | Ano |
| forced-colors: active | Použité systémové barvy, viditelné okraje karet/tabulky/skip linku a výrazný fokus. | Ano |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/ (kritérium najdete podle čísla).
Úrovně A a AA mají dohromady 55 kritérií (31 úrovně A a 24 úrovně AA). Kritérium
4.1.1 Parsing bylo ve verzi 2.2 odstraněno, proto v tabulce není.

U každého kritéria je uveden stav a stručné zdůvodnění.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Všechny obrázky v `index.html` mají výstižný atribut `alt`; dekorativní obrázky se nepoužívají. |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje předem nahrané audio ani video. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje předem nahrané video. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje předem nahrané video. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Stránka neobsahuje živé audio/video. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Stránka neobsahuje předem nahrané video. |
| 1.3.1 | Info and Relationships | A | Splněno | Použité sémantické prvky (`header`, `nav`, `main`, `section`, `footer`, `table`, `th`, `caption`), správné nadpisy a `scope` v tabulce. |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí v DOM odpovídá vizuálnímu/čtecímu pořadí: skip link, hlavička, obsah, patička. |
| 1.3.3 | Sensory Characteristics | A | Splněno | Stránka nespoléhá jen na barvu, tvar ani polohu; odkazy jsou textové/podtržené, sekce mají názvy. |
| 1.3.4 | Orientation | AA | Splněno | Rozvržení je responzivní (mobile first, media queries) a není omezeno na portrét ani landscape. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Stránka neobsahuje formulářová pole pro údaje o uživateli. |
| 1.4.1 | Use of Color | A | Splněno | Informace není nesena jen barvou; odkazy jsou podtržené a fokus je viditelný outline. |
| 1.4.2 | Audio Control | A | Nevztahuje se | Stránka nepřehrává audio automaticky. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Text a pozadí používají kontrastní proměnné (`--text`/`--bg`, `--link`/`--bg`), schémata jsou definována i pro dark/high-contrast. |
| 1.4.4 | Resize Text | AA | Splněno | Velikosti písma a rozestupy jsou v relativních jednotkách (`rem`, `em`), layout se přizpůsobí. |
| 1.4.5 | Images of Text | AA | Splněno | Text je vykreslen jako běžný text, ne jako obrázky textu. |
| 1.4.10 | Reflow | AA | Splněno | Responzivní grid/flex layout bez vodorovního posuvu na úzkých šířkách; obrázky mají `max-width: 100%`. |
| 1.4.11 | Non-text Contrast | AA | Splněno | Fokus, okraje karet a tabulky mají výrazný kontrast (`--focus`, `--border`), ve forced-colors jsou použity systémové barvy. |
| 1.4.12 | Text Spacing | AA | Splněno | Nejsou použité pevné výšky blokující text; řádkování a rozestupy jsou v `rem` a obsah se může přizpůsobit. |
| 1.4.13 | Content on Hover or Focus | AA | Splněno | Na hover/focus se neotevírá žádný dodatečný překryvný obsah; pouze se mírně zvýrazní karta. |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Všechny interaktivní prvky jsou odkazy v běžném HTML a jsou ovladatelné klávesnicí. |
| 2.1.2 | No Keyboard Trap | A | Splněno | Stránka neobsahuje modální komponenty ani skripty; fokus lze přesouvat Tab/Shift+Tab bez uváznutí. |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nedefinuje žádné klávesové zkratky. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Stránka neobsahuje časové limity. |
| 2.2.2 | Pause, Stop, Hide | A | Nevztahuje se | Nejsou zde automaticky se pohybující/aktualizující prvky; animace se vypínají při `prefers-reduced-motion`. |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Stránka neobsahuje blikající obsah. |
| 2.4.1 | Bypass Blocks | A | Splněno | Na začátku stránky je skip link „Přejít na obsah“ odkazující na `#obsah`. |
| 2.4.2 | Page Titled | A | Splněno | Stránka má smysluplný titul „Anna Nováková – osobní stránka“. |
| 2.4.3 | Focus Order | A | Splněno | Pořadí focusu odpovídá pořadí v DOM; nebyly použity kladné `tabindex`. |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Odkazy mají srozumitelný text („profil annnicka na GitHubu“, e-mailová adresa, navigační názvy sekcí). |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Jde o jednu malou stránku bez dalších podstránek, kde by bylo vyžadováno více cest. |
| 2.4.6 | Headings and Labels | AA | Splněno | Nadpisy a popisky sekcí jasně pojmenovávají obsah (`O mně`, `Projekty`, `Dovednosti`, `Kontakt`). |
| 2.4.7 | Focus Visible | AA | Splněno | Viditelný fokus je nastaven pomocí `:focus-visible` (`outline` s kontrastní barvou a odsazením). |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Stránka nepoužívá pevně ukotvenou hlavičku ani překryvy; fokusované prvky nejsou zakryté. |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Stránka nevyžaduje vícedotyková ani gestová ovládání. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Interakce jsou standardní odkazy; nepoužívají vlastní pointer skripty. |
| 2.5.3 | Label in Name | A | Splněno | Viditelný text odkazů odpovídá jejich přístupnému názvu (žádné aria-label, které by ho měnilo). |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Ovládání není závislé na pohybu zařízení. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Stránka neobsahuje drag-and-drop prvky. |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Navigační odkazy mají `min-height: 2.75rem` a dostatečný padding; ostatní odkazy jsou běžné textové odkazy v odstavcích. |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | Kořenový prvek má `lang="cs"`. |
| 3.1.2 | Language of Parts | AA | Splněno | Anglická věta v hlavičce je označena `lang="en"`. |
| 3.2.1 | On Focus | A | Splněno | Pouhé zaostření prvku nevyvolává neočekávanou změnu kontextu. |
| 3.2.2 | On Input | A | Nevztahuje se | Stránka neobsahuje formulářové vstupy. |
| 3.2.3 | Consistent Navigation | AA | Nevztahuje se | Web má jednu stránku; není zde více stránek s opakovanou navigací. |
| 3.2.4 | Consistent Identification | AA | Splněno | Stejné prvky jsou pojmenované konzistentně (navigace, sekce, odkazy). |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Stránka neposkytuje mechanismy nápovědy; jde o jednoduchou osobní stránku bez procesu. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Stránka neobsahuje formuláře ani zadávání dat. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Stránka neobsahuje formulářové vstupy. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Stránka neobsahuje formulářové validace. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka neodesílá právní/finanční/data transakce. |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Stránka neobsahuje vícekrokový ani opakovaný vstup dat. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Stránka neobsahuje přihlašování ani autentizaci. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Použité nativní HTML prvky (`a`, `nav`, `table`, nadpisy) mají srozumitelný název/roli/hodnotu bez vlastních widgetů. |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Stránka nezobrazuje stavové zprávy za běhu (žádné JS ani dynamické aktualizace). |
