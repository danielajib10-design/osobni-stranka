# Zpráva o přístupnosti

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | 88 | 100 |
| WAVE (Errors a Contrast Errors) | 2 Errors, 0 Contrast Errors | 0 Errors, 0 Contrast Errors |
| Test klávesnicí | Fokus nebyl v běžném režimu vidět | Všechny prvky jsou dosažitelné a fokus je výrazný |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Obrázky projektů měly obecný text `alt="Fotka projektu"` a odkaz na e-mail měl v atributu `href` text `mailto:TODO` | Ruční kontrola / WAVE | `8a8bfb4` | 1.1.1, 2.4.4 |
| Chyběl viditelný rámeček fokusu (`:focus-visible`) a styly pro `.skip-link` v běžném režimu | Test klávesnicí | `37b7020` | 2.4.7, 2.4.1 |
| Barva odkazů `--link-color` měla nižší kontrast vůči světlému pozadí | Lighthouse / WAVE | `e11e585` | 1.4.3 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Pozadí se přepnulo na tmavou (#121212), text na světlou (#f0f0f0), posuvníky ztmavly. | Ano |
| prefers-contrast: more | Pozadí čistě bílé, text černý, rámečky karet zesílené na 0.25rem, odkazy výrazně podtržené. | Ano |
| prefers-reduced-motion: reduce | Vypnulo se plynulé rolování i animace karet při najetí myší. | Ano |
| prefers-reduced-transparency: reduce | Karty mají plnou barvu pozadí bez průhlednosti a bez rozostření (backdrop-filter: none). | Ano |
| forced-colors: active | Okraje karet, tabulek a fokusu se vykreslily pomocí systémových barev CanvasText a Highlight. | Ano |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/ (kritérium najdete podle čísla).
Úrovně A a AA mají dohromady 55 kritérií (31 úrovně A a 24 úrovně AA). Kritérium
4.1.1 Parsing bylo ve verzi 2.2 odstraněno, proto v tabulce není.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Všechny obrázky v sekcích O mně a Projekty mají výstižný atribut alt. |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Na stránce není žádné audio ani video. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Na stránce není žádné video se zvukem. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Na stránce není žádné video. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Na stránce není živé vysílání. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Na stránce není žádné video. |
| 1.3.1 | Info and Relationships | A | Splněno | Použity sémantické značky (header, nav, main, section, article, footer), nadpisy h1–h3 bez přeskakování a tabulky s caption a th scope. |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí prvků v HTML odpovídá vizuálnímu zobrazení na všech šířkách obrazovky. |
| 1.3.3 | Sensory Characteristics | A | Splněno | Žádný pokyn na stránce neodkazuje pouze na tvar, velikost nebo umístění prvku. |
| 1.3.4 | Orientation | AA | Splněno | Stránka se přizpůsobí zobrazení na výšku i na šířku bez omezení orientace. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Na stránce není žádný formulář pro zadávání osobních údajů. |
| 1.4.1 | Use of Color | A | Splněno | Odkazy jsou odlišené nejen barvou, ale i podtržením (text-decoration: underline). |
| 1.4.2 | Audio Control | A | Nevztahuje se | Na stránce se automaticky nepřehrává žádný zvuk. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Kontrast textu i odkazů vůči pozadí přesahuje poměr 4.5:1 ve světlém i tmavém režimu. |
| 1.4.4 | Resize Text | AA | Splněno | Velikosti písma jsou v jednotkách rem a při zvětšení na 200 % se nic nepřekrývá ani nemizí. |
| 1.4.5 | Images of Text | AA | Splněno | Veškerý text je zapsaný jako skutečný HTML text, nikoli jako obrázek. |
| 1.4.10 | Reflow | AA | Splněno | Při přiblížení na 400 % (šířka 320 px) nevzniká vodorovný posuvník a obsah se zalomí do jednoho sloupce. |
| 1.4.11 | Non-text Contrast | AA | Splněno | Rámečky karet, tabulek a obrys fokusu mají kontrast alespoň 3:1 vůči okolí. |
| 1.4.12 | Text Spacing | AA | Splněno | Při úpravě řádkování a rozestupů slov/písmen v DevTools zůstává text čitelný a nic se neořezává. |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Na stránce se při najetí myší nebo zaostření nezobrazuje žádný vyskakovací obsah (tooltipy). |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Celou stránku včetně navigace a odkazů lze ovládat pouze klávesou Tab a Enter. |
| 2.1.2 | No Keyboard Trap | A | Splněno | Fokus klávesnice nikde neuvízne a lze se volně pohybovat vpřed i vzad (Shift+Tab). |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nepoužívá žádné jednoznakové klávesové zkratky. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Na stránce není žádný časový limit. |
| 2.2.2 | Pause, Stop, Hide | A | Nevztahuje se | Na stránce se nic automaticky nepohybuje, nebliká ani neposouvá. |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Na stránce není žádný blikající obsah. |
| 2.4.1 | Bypass Blocks | A | Splněno | Na začátku stránky je funkční odkaz „Přejít na obsah“ (.skip-link), který přeskočí hlavičku a navigaci. |
| 2.4.2 | Page Titled | A | Splněno | Stránka má výstižný titulek „Daniel Ajib – osobní stránka“ v prvku title. |
| 2.4.3 | Focus Order | A | Splněno | Pořadí procházení prvky klávesou Tab odpovídá logické struktuře stránky shora dolů. |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Všechny odkazy v navigaci i v kontaktu mají jasný text, ze kterého je zřejmý jejich cíl. |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Jde o jednostránkovou prezentaci (single-page), nikoli web s více podstránkami. |
| 2.4.6 | Headings and Labels | AA | Splněno | Nadpisy sekcí (O mně, Projekty, Dovednosti, Kontakt) i popisky tabulek přesně popisují svůj obsah. |
| 2.4.7 | Focus Visible | AA | Splněno | Aktivní prvek při ovládání klávesnicí má výrazný obrys pomocí :focus-visible. |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Stránka nepoužívá fixní (sticky) hlavičku ani lišty, takže žádný prvek se zaostřením není zakrytý. |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Ovládání nevyžaduje žádná vícedotyková gesta ani tažení po dráze. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Odkazy se aktivují standardně až při uvolnění tlačítka myši/dotyku. |
| 2.5.3 | Label in Name | A | Splněno | Viditelný text všech odkazů odpovídá jejich přístupnému názvu (nejsou přepsány jiným aria-label). |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Stránka nevyužívá senzory pohybu ani naklánění zařízení. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Na stránce nejsou žádné prvky ovládané přetahováním (drag and drop). |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Odkazy v navigaci i v obsahu mají dostatečnou výšku řádku a rozestupy (více než 24 × 24 px). |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | Kořenový prvek html má nastavený atribut lang="cs". |
| 3.1.2 | Language of Parts | AA | Splněno | Celý text stránky je v češtině (případné cizojazyčné výrazy jsou běžné technické názvy jako Java, C#). |
| 3.2.1 | On Focus | A | Splněno | Pouhé najetí fokusem na odkaz nevyvolá přesměrování ani jinou neočekávanou změnu. |
| 3.2.2 | On Input | A | Nevztahuje se | Na stránce nejsou žádné formulářové vstupy. |
| 3.2.3 | Consistent Navigation | AA | Nevztahuje se | Web tvoří jediná stránka s jednou navigační lištou. |
| 3.2.4 | Consistent Identification | AA | Splněno | Opakující se prvky (karty projektů, tabulky dovedností) mají jednotnou strukturu a pojmenování. |
| 3.2.6 | Consistent Help (nové) | A | Splněno | Kontaktní údaj (e-mail) je vždy na stejném místě v sekci Kontakt v dolní části stránky. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Na stránce není žádný formulář, který by mohl hlásit chybu vstupu. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Na stránce nejsou žádná vstupní pole. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Na stránce nejsou žádné formuláře. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka neumožňuje odesílání právních ani finančních dat. |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Na stránce není vícekrokový formulář ani zadávání dat. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Stránka neobsahuje žádné přihlašování. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Všechny odkazy, nadpisy a tabulky používají nativní HTML značky se správnou rolí a názvem. |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Stránka nezobrazuje žádné dynamické stavové zprávy bez změny fokusu. |