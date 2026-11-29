# Zpráva o přístupnosti (WCAG 2.2 úroveň AA)

## Použité nástroje a metody testování
* **Lighthouse (Chrome DevTools):** skóre Accessibility **100 / 100** (Desktop i Mobile).
* **WAVE Evaluation Tool:** 0 Errors, 0 Contrast Errors.
* **W3C Markup & CSS Validator:** ověřena validita HTML5 a CSS3.
* **Ruční testování:** průchod celou stránkou pouze klávesnicí (`Tab`, `Shift+Tab`, `Enter`), přiblížení na 200 % a 400 % (šířka 320 px), kontrola rozestupů textu (WCAG 1.4.12) a emulace všech CSS media rules v panelu DevTools Rendering (`prefers-color-scheme`, `prefers-contrast`, `prefers-reduced-motion`, `prefers-reduced-transparency`, `forced-colors` a jejich kombinace).

## Nálezy z testování a jejich opravy

| Č. | Nález | Kritérium WCAG 2.2 | Způsob opravy | Commit |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Externí odkaz na GitHub (`target="_blank"`) neupozorňoval uživatele čtečky obrazovky ani vizuálně na otevření v novém okně. | 2.4.4 Účel odkazu (A) / 3.2.5 (AAA) | Doplněn text `(otevře se v novém okně)` přímo do textu odkazu v sekci Kontakt. | `7521bae` |
| 2 | Řádkové odkazy v hlavním obsahu měly výšku klikací plochy menší než 24 × 24 CSS px. | 2.5.8 Velikost cíle (minimum) (AA) | Nastaven `display: inline-block`, `min-height: 1.5rem` a vnitřní odsazení pro `main a`. | `5172fc9` |
| 3 | Tabulka dovedností mohla při 400% přiblížení (šířka 320 px) způsobit vodorovné přetékání stránky. | 1.4.10 Přeformátování (AA) | Tabulka obalena prvkem `<div class="table-wrap">` s `overflow-x: auto`. | `c4ee801` |

## Přehled splnění kritérií WCAG 2.2 (úrovně A a AA)

### 1. Vnímatelnost (Perceivable)

| Kritérium | Název | Úroveň | Stav | Zdůvodnění |
| :--- | :--- | :---: | :--- | :--- |
| 1.1.1 | Netextový obsah | A | Splněno | Profilová fotografie i obrázky projektů mají výstižný atribut `alt`. |
| 1.2.1 | Pouze zvuk a pouze video (předtočené) | A | Nevztahuje se | Stránka neobsahuje audio ani video. |
| 1.2.2 | Titulky (předtočené) | A | Nevztahuje se | Stránka neobsahuje video. |
| 1.2.3 | Audiodeskripce nebo mediální alternativa (předtočené) | A | Nevztahuje se | Stránka neobsahuje video. |
| 1.2.4 | Titulky (živé) | AA | Nevztahuje se | Stránka neobsahuje živé vysílání. |
| 1.2.5 | Audiodeskripce (předtočená) | AA | Nevztahuje se | Stránka neobsahuje video. |
| 1.3.1 | Informace a vztahy | A | Splněno | Použity sémantické značky (`header`, `nav`, `main`, `section`, `article`, `footer`, `blockquote`, `address`), nadpisy `h1`–`h3` bez přeskakování úrovní a tabulka s `caption` a `th scope`. |
| 1.3.2 | Smysluplné pořadí | A | Splněno | Pořadí prvků v DOM odpovídá vizuálnímu pořadí čtení na všech zařízeních. |
| 1.3.3 | Smyslové charakteristiky | A | Splněno | Pokyny a navigace se neodkazují pouze na tvar, velikost nebo umístění prvku. |
| 1.3.4 | Orientace | AA | Splněno | Stránka funguje na výšku i na šířku bez omezení orientace obrazovky. |
| 1.3.5 | Určení účelu vstupu | AA | Nevztahuje se | Stránka neobsahuje formulářová vstupní pole. |
| 1.4.1 | Použití barvy | A | Splněno | Odkazy v textu jsou odlišeny podtržením (`text-decoration: underline`), nejen barvou. |
| 1.4.2 | Ovládání zvuku | A | Nevztahuje se | Stránka nepřehrává žádný zvuk. |
| 1.4.3 | Kontrast (minimální) | AA | Splněno | Kontrast textu vůči pozadí přesahuje 4,5 : 1 ve světlém i tmavém režimu (ověřeno v Lighthouse a WAVE). |
| 1.4.4 | Změna velikosti textu | AA | Splněno | Velikosti písma i mezer jsou zadány v relativních jednotkách `rem`, text lze zvětšit na 200 % bez ztráty obsahu. |
| 1.4.5 | Vyobrazení textu | AA | Splněno | Veškerý text je zapsán jako skutečný HTML text, nikoli v obrázcích. |
| 1.4.10 | Přeformátování (Reflow) | AA | Splněno | Rozvržení mobile-first s `@media (min-width)` a `.table-wrap` funguje při šířce 320 px (400 % zoom) bez vodorovného posuvníku celé stránky. |
| 1.4.11 | Netextový kontrast | AA | Splněno | Okraje karet, tabulky i indikátory fokusu (`outline: 3px solid`) mají kontrastní poměr vyšší než 3 : 1. |
| 1.4.12 | Rozestupy textu | AA | Splněno | Při navýšení `line-height`, `letter-spacing` a `word-spacing` nedochází k oříznutí ani překrytí textu. |
| 1.4.13 | Obsah při najetí ukazatelem nebo zaostření | AA | Splněno | Stránka nepoužívá vyskakovací prvky (tooltips/modály) při najetí myší ani při zaostření. |

### 2. Ovladatelnost (Operable)

| Kritérium | Název | Úroveň | Stav | Zdůvodnění |
| :--- | :--- | :---: | :--- | :--- |
| 2.1.1 | Klávesnice | A | Splněno | Veškeré interaktivní prvky (skip link, odkazy v navigaci a kontaktu) jsou ovladatelné klávesnicí. |
| 2.1.2 | Žádná past na klávesnici | A | Splněno | Fokus lze klávesami `Tab` a `Shift+Tab` plynule přesouvat celou stránkou tam i zpět. |
| 2.1.4 | Klávesové zkratky | A | Nevztahuje se | Stránka nedefinuje vlastní jednoznakové klávesové zkratky. |
| 2.2.1 | Nastavitelný čas | A | Nevztahuje se | Stránka neobsahuje žádné časové limity. |
| 2.2.2 | Pozastavení, zastavení, skrytí | A | Nevztahuje se | Stránka neobsahuje automaticky běžící animace delší než 5 sekund ani posuvný obsah. |
| 2.3.1 | Tři záblesky nebo pod prahovou hodnotou | A | Splněno | Na stránce se nevyskytují žádné blikající prvky. |
| 2.4.1 | Přeskočení bloků | A | Splněno | Na začátku stránky je funkční `.skip-link` („Přejít na obsah“) cílící na `#obsah`. |
| 2.4.2 | Titulek stránky | A | Splněno | Element `<title>` obsahuje výstižný název „Ondřej Ptáček – osobní stránka“. |
| 2.4.3 | Pořadí prvků při zaostření | A | Splněno | Pořadí fokusu odpovídá logické struktuře stránky (skip link → navigace → odkazy v kontaktu). |
| 2.4.4 | Účel odkazu (v kontextu) | A | Splněno | Všechny odkazy mají srozumitelný text včetně upozornění na otevření v novém okně. |
| 2.4.5 | Více způsobů | AA | Nevztahuje se | Jedná se o jednostránkovou prezentaci (single-page), nikoli web o více stránkách. |
| 2.4.6 | Nadpisy a popisky | AA | Splněno | Nadpisy sekcí (`O mně`, `Projekty`, `Dovednosti`, `Kontakt`) přesně popisují následující obsah. |
| 2.4.7 | Viditelné zaostření | AA | Splněno | Pravidlo `:focus-visible` vykresluje výrazný 3px obrys kolem každého zaostřeného prvku. |
| 2.4.11 | Nezakryté zaostření (minimální) | AA | Splněno | Stránka nepoužívá fixní/lepivou hlavičku ani překryvné lišty, takže zaostřený prvek není nikdy zakryt. |
| 2.5.1 | Gesta ukazatelem | A | Splněno | Ovládání nevyžaduje vícedotyková ani složitá gesta. |
| 2.5.2 | Zrušení akce ukazatelem | A | Splněno | Aktivace odkazů probíhá standardně až při uvolnění tlačítka myši/dotyku. |
| 2.5.3 | Popisek v názvu | A | Splněno | Viditelné texty odkazů odpovídají jejich přístupným názvům. |
| 2.5.4 | Ovládání pohybem | A | Nevztahuje se | Stránka nevyužívá senzory pohybu zařízení. |
| 2.5.7 | Pohyby tažením | AA | Nevztahuje se | Na stránce nejsou prvky ovládané tažením (drag-and-drop). |
| 2.5.8 | Velikost cíle (minimální) | AA | Splněno | Všechny odkazy v navigaci i v obsahu mají výšku a šířku minimálně 24 × 24 CSS px. |

### 3. Srozumitelnost (Understandable)

| Kritérium | Název | Úroveň | Stav | Zdůvodnění |
| :--- | :--- | :---: | :--- | :--- |
| 3.1.1 | Jazyk stránky | A | Splněno | Na kořenovém elementu je nastaven atribut `<html lang="cs">`. |
| 3.1.2 | Jazyk částí | AA | Splněno | Běžné názvy technologií (Java, Python, GitHub) jsou součástí českého odborného textu; žádné delší cizojazyčné pasáže se nevyskytují. |
| 3.2.1 | Při zaostření | A | Splněno | Pouhé zaostření prvku klávesnicí nevyvolává žádnou změnu kontextu ani přesměrování. |
| 3.2.2 | Při zadání | A | Nevztahuje se | Stránka neobsahuje formulářové prvky měnící nastavení. |
| 3.2.3 | Konzistentní navigace | AA | Splněno | Hlavní navigace má pevné pořadí položek v hlavičce stránky. |
| 3.2.4 | Konzistentní identifikace | AA | Splněno | Prvky se stejnou funkcí (karty projektů, odkazy) jsou označeny a stylovány jednotně. |
| 3.2.6 | Konzistentní nápověda | A | Nevztahuje se | Jednostránková prezentace neobsahuje mechanismus nápovědy ani chatbota. |
| 3.3.1 | Identifikace chyby | A | Nevztahuje se | Stránka neobsahuje formuláře se vstupní validací. |
| 3.3.2 | Popisky nebo instrukce | A | Nevztahuje se | Stránka neobsahuje formulářové vstupy. |
| 3.3.3 | Návrh opravy chyby | AA | Nevztahuje se | Stránka neobsahuje formuláře. |
| 3.3.4 | Prevence chyb (právní, finanční, datové) | AA | Nevztahuje se | Stránka nezpracovává právní ani finanční transakce. |
| 3.3.7 | Nadbytečné zadávání údajů | A | Nevztahuje se | Stránka neobsahuje vícekrokové zadávání údajů. |
| 3.3.8 | Přístupné ověřování (minimální) | AA | Nevztahuje se | Stránka neobsahuje přihlašování ani autentizaci. |

### 4. Robustnost (Robust)

| Kritérium | Název | Úroveň | Stav | Zdůvodnění |
| :--- | :--- | :---: | :--- | :--- |
| 4.1.2 | Název, role, hodnota | A | Splněno | Všechny interaktivní prvky používají nativní HTML značky (`<a>`) s korektní rolí a textovým názvem. |
| 4.1.3 | Stavová hlášení | AA | Nevztahuje se | Na stránce se dynamicky nezobrazují stavová hlášení bez přesunu fokusu. |