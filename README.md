# Osobní webová stránka – Ondřej Ptáček

Responzivní a přístupná osobní prezentace vytvořená v sémantickém HTML5 a moderním CSS3 s důrazem na soulad se standardem **WCAG 2.2 na úrovni AA** a přizpůsobení systémovým nastavením uživatele pomocí CSS media rules.

* **Živá verze stránky (GitHub Pages):** https://ptaky.github.io/osobni-stranka/
* **Zpráva o přístupnosti:** [ACCESSIBILITY.md](ACCESSIBILITY.md)

## Přehled použitých Media Rules

| Pravidlo (`@media`) | Co se mění a proč |
| :--- | :--- |
| `@media (min-width: 40em)` / `60em` / `80em` | Rozvržení mobile-first se plynule mění z jednoho sloupce na mobilu na 2 a 3 sloupce na tabletu a monitoru, aby nevznikal vodorovný posuvník a prostor byl dobře využit. |
| `@media (prefers-color-scheme: dark)` | Přepne barevné proměnné a systémové posuvníky (`color-scheme`) do tmavého schématu pro pohodlné čtení v šeru a úsporu zraku. |
| `@media (prefers-contrast: more)` | Nastaví čistě černobílý kontrast na úrovni WCAG AAA, zesílí rámečky prvků, podtrhne všechny odkazy a odstraní stíny i přechody za textem. |
| `@media (prefers-reduced-motion: reduce)` | Vypne vstupní animaci karet, posun při najetí myší i plynulé rolování (`scroll-behavior: auto`) pro uživatele citlivé na pohyb. |
| `@media (prefers-reduced-transparency: reduce)` | Nahradí poloprůhledné pozadí karet a rozostření (`backdrop-filter`) plnou neprůhlednou barvou pro lepší čitelnost textu. |
| `@media (forced-colors: active)` | Nahradí ztracené stíny výraznými okraji v systémových barvách (`CanvasText`, `ButtonBorder`, `Highlight`), aby byly prvky i fokus viditelné v režimu vysokého kontrastu Windows. |
| `@media (prefers-color-scheme: dark) and (prefers-contrast: more)` | Kombinuje tmavý režim s nejvyšším kontrastem (bílý text a bílé rámečky na čistě černém pozadí) pro uživatele vyžadující oba režimy současně. |