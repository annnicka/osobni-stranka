# Zpráva o přístupnosti

Zpráva popisuje stav přístupnosti osobní stránky podle standardu WCAG 2.2 (úrovně A a AA),
výsledky testování, testování media dotazů a přehled nalezených problémů včetně opravných commitů.

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | Částečné výhrady (odkazy, kontrast/stylování) | Ověřeno v DevTools (cíl 95+) |
| WAVE (Errors a Contrast Errors) | Chybějící `mailto:` / kontext odkazů a úpravy stylů | Opraveno v samostatných commitech |
| Test klávesnicí | Skip link a navigace ověřeny klávesou Tab a Enter | Průchod Tab, Shift+Tab a Enter s viditelným `:focus-visible` |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| E-mailový odkaz v kontaktu bez `mailto:` a s obecným textem „email“ | Kontrola kódu a chování odkazu | `8aa8230` | 2.4.4 |
| Anglická věta v hlavičce bez atributu `lang="en"` v českém dokumentu | Kontrola jazykových značek v HTML | `c34cc4d` | 3.1.2 |
| Chybějící napojení proměnných pro pozadí a text v `body` (`var(--bg)` a `var(--text)`) | Kontrola CSS a emulace zobrazení | `fb99ead` | 1.4.3 |
| Doplnění pravidel v CSS pro `prefers-reduced-transparency` a širší zlom (`80em`) | Kontrola media dotazů v CSS | `b67829f` | 1.4.11 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | V DevTools emulován tmavý režim, proměnné a `color-scheme: light dark` | Ano |
| prefers-contrast: more | V DevTools emulován vyšší kontrast, výraznější ohraničení a proměnné | Ano |
| prefers-reduced-motion: reduce | Potlačení animací a přechodů, zachování čitelnosti a layoutu | Ano |
| prefers-reduced-transparency: reduce | Karty bez průhlednosti a rozostření pozadí přes `var(--card)` | Ano |
| forced-colors: active | Ohraničení a prvky přizpůsobeny systémovým barvám (`CanvasText`, `Highlight`) | Ano |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/ (kritérium najdete podle čísla).
Úrovně A a AA mají dohromady 55 kritérií (31 úrovně A a 24 úrovně AA). Kritérium
4.1.1 Parsing bylo ve verzi 2.2 odstraněno, proto v tabulce není.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Obrázky v sekcích mají atribut `alt` (např. u projektů a sekce O mně) |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Na stránce nejsou samostatné zvukové ani obrazové záznamy |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Na stránce nejsou předtočená videa se zvukem |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Na stránce nejsou videa vyžadující zvukový popis |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Na stránce není živé vysílání |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Na stránce nejsou předtočená videa se zvukem |
| 1.3.1 | Info and Relationships | A | Splněno | Sémantické prvky (`header`, `nav`, `main`, `section`, `article`, `footer`), nadpisy `h1`–`h3` a tabulka s `caption` a `th scope` |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí prvků v HTML odpovídá logickému čtení i vizuálnímu toku |
| 1.3.3 | Sensory Characteristics | A | Splněno | Pokyny a popisy nespoléhají pouze na tvar, barvu nebo polohu |
| 1.3.4 | Orientation | AA | Splněno | Layout v CSS gridu a flexboxu funguje na výšku i na šířku bez omezení orientace |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Na stránce nejsou vstupní formulářová pole pro osobní údaje uživatele |
| 1.4.1 | Use of Color | A | Splněno | Odkazy jsou podtržené (`text-decoration: underline`) a nespoléhají jen na barvu |
| 1.4.2 | Audio Control | A | Nevztahuje se | Na stránce se automaticky nepřehrává žádný zvuk |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Text a barvy v `body` a `:root` mají nastavený kontrast a ověřují se v nástrojích |
| 1.4.4 | Resize Text | AA | Splněno | Velikosti písma jsou v jednotkách `rem` a stránka zůstává čitelná při zvětšení |
| 1.4.5 | Images of Text | AA | Splněno | Texty jsou tvořeny reálným HTML textem, nikoli obrázky textu |
| 1.4.10 | Reflow | AA | Splněno | Responzivní rozvržení s media dotazy a `max-width` brání vodorovnému posouvání |
| 1.4.11 | Non-text Contrast | AA | Splněno | Okraje karet, tabulky a fokus mají definované ohraničení a kontrast |
| 1.4.12 | Text Spacing | AA | Splněno | Řádkování (`line-height: 1.6`) a rozvržení umožňují úpravu rozestupů bez ořezu |
| 1.4.13 | Content on Hover or Focus | AA | Splněno | Na stránce nejsou vyskakovací vrstvy zobrazované jen při najetí nebo fokusu |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Všechny odkazy a interaktivní prvky jsou dostupné klávesou `Tab` |
| 2.1.2 | No Keyboard Trap | A | Splněno | Při průchodu stránkou klávesnicí nikde nevzniká klávesnicová past |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nedefinuje žádné jednoznakové klávesové zkratky |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Na stránce nejsou žádné časové limity |
| 2.2.2 | Pause, Stop, Hide | A | Splněno | Stránka nemá rušivé automatické animace ani posouvající se obsah |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Na stránce nic nebliká ani neproblikává nad povoleným prahem |
| 2.4.1 | Bypass Blocks | A | Splněno | Na začátku stránky je odkaz `.skip-link` („Přejít na obsah“) mířící na `#obsah` |
| 2.4.2 | Page Titled | A | Splněno | Stránka má výstižný prvek `<title>` v hlavičce dokumentu |
| 2.4.3 | Focus Order | A | Splněno | Pořadí fokusu odpovídá logickému pořadí prvků v HTML dokumentu |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Texty odkazů v navigaci i e-mailový odkaz s `mailto:` jasně vyjadřují cíl |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Jde o jednostránkový osobní web s kotvami v navigaci a bez vyhledávání/mapy webu |
| 2.4.6 | Headings and Labels | AA | Splněno | Sekce a články mají sémantické nadpisy (`h1`–`h3`) a navigace má `aria-label` |
| 2.4.7 | Focus Visible | AA | Splněno | Pravidlo `:focus-visible` zobrazuje viditelný obrys (`outline`) u zaostřených prvků |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Na stránce není fixní lišta zakrývající zaostřené prvky při průchodu klávesnicí |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Ovládání nevyžaduje vícedotyková ani tažná gesta |
| 2.5.2 | Pointer Cancellation | A | Splněno | Standardní odkazy se aktivují běžným způsobem bez nechtěného spuštění na `pointerdown` |
| 2.5.3 | Label in Name | A | Splněno | Viditelný text odkazů odpovídá jejich přístupnému názvu |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Stránka nevyužívá ovládání pohybem zařízení |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Stránka neobsahuje prvky ovládané přetahováním |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Odkazy v navigaci a skip link mají odsazení (`padding`) a rozestupy |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | Kořenový prvek má atribut `lang="cs"` |
| 3.1.2 | Language of Parts | AA | Splněno | Cizojazyčný text v hlavičce má atribut `lang="en"` |
| 3.2.1 | On Focus | A | Splněno | Samotné zaostření prvku nezpůsobuje neočekávanou změnu kontextu |
| 3.2.2 | On Input | A | Nevztahuje se | Na stránce nejsou formulářové ovládací prvky měnící kontext při vstupu |
| 3.2.3 | Consistent Navigation | AA | Splněno | Hlavní navigace je umístěna přehledně v záhlaví se stálým pořadím položek |
| 3.2.4 | Consistent Identification | AA | Splněno | Stejné prvky a odkazy mají konzistentní označení |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Stránka nemá vyhrazený mechanismus nápovědy; kontaktní údaje jsou v sekci Kontakt |
| 3.3.1 | Error Identification | A | Nevztahuje se | Na stránce nejsou formuláře s validací chyb |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Na stránce nejsou formulářová pole vyžadující popisky nebo instrukce |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Na stránce nejsou formuláře s návrhy oprav chyb |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka neprovádí právní, finanční ani datové transakce |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Stránka neobsahuje vícestupňové zadávání stejných údajů |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Stránka nemá přihlašování ani ověřování uživatele |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Použity standardní prvky HTML (`a`, `ul`, `li`, `table`, `main`, `section`) se známou rolí a názvem |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Na stránce se dynamicky neobjevují stavové zprávy vyžadující `role="status"` / `aria-live` |