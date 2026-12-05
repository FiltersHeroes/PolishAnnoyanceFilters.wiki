# ![uBO][uBO] uBlock Origin

1. Wejdź w ustawienia rozszerzenia ![uBO][uBO-16] uBlock Origin 
    - aby to zrobić kliknij lewym przyciskiem myszy na jego ikonę (zwykle znajduje się po prawej stronie od paska adresu), a następnie kliknij przycisk trzech zębatek pod dużym przyciskiem zasilania (power).

2. Otwórz zakładkę “Listy filtrów”.

3. Zaznacz/rozwiń opcję “Importuj” znajdującą się na samym dole strony.

4. W poniższe pole tekstowe wklej podany link:

    ```
    https://raw.githubusercontent.com/FiltersHeroes/PolishAnnoyanceFilters/master/PPB.txt
    ```

   W przypadku posiadania uBlocka Origin w starszej wersji niż `1.14.25`, wklej również do pola tekstowego:

   ```
   https://raw.githubusercontent.com/FiltersHeroes/PolishAnnoyanceFilters/master/PAF_supp.txt
   https://raw.githubusercontent.com/FiltersHeroes/PolishAnnoyanceFilters/master/PAF_tagged_internal_links.txt
   https://raw.githubusercontent.com/FiltersHeroes/PolishAnnoyanceFilters/master/PAF_pop-ups_supp.txt
   https://raw.githubusercontent.com/FiltersHeroes/PolishAnnoyanceFilters/master/PAF_push_supp.txt
   https://raw.githubusercontent.com/FiltersHeroes/PolishAnnoyanceFilters/master/PAF_scrolling_videos_supp.txt
   https://raw.githubusercontent.com/FiltersHeroes/PolishAnnoyanceFilters/master/PAF_contact_feedback_widgets_supp.txt
   https://raw.githubusercontent.com/FiltersHeroes/PolishAnnoyanceFilters/master/PAF_backgrounds_self-adv_supp.txt
   https://raw.githubusercontent.com/FiltersHeroes/PolishAnnoyanceFilters/master/PAF_comeback_titles.txt
   https://raw.githubusercontent.com/FiltersHeroes/PolishAnnoyanceFilters/master/PAF_other_elements_supp.txt
   ```
   


5. Kliknij przycisk “Zastosuj zmiany” znajdujący się w lewym lub prawym* górnym rogu ustawień uBlock Origin.

   _\* - w starszym uBo przycisk był na prawo i pozostał tam tylko dla alfabetów pisanych od prawej do lewej (np. arabski, perski, hebrajski)_

Gotowe.

---

# <img src="https://cdn.adguardcdn.com/website/adguard.com/media-kits/logos/logo_adguard_shield.png?nc=1" width="32" height="32"> AdGuard

<ul><dl>
  <dt>Dodatki MV2, Aplikacje</dt>
  <dd>W oprogramowaniu AdGuard lista filtrów jest do znalezienia w ustawieniach w sekcji “Filtry” ➡️ “Regionalne”.</dd>

  <dt>Dodatki MV3</dt>
  <dd>W przypadku rozszerzenia MV3 dla Chrome (w przyszłości być może też Edge i Opery) wymagana jest najnowsza wersja dodatku, która przywraca import niestandardowych list i odblokowała import dużych projektów (na problem z przekroczeniem limitu używanych reguł MV3 nie możemy za dużo poradzić, gdy ktoś nie może zmienić przeglądarki lub przejść na płatną aplikację AdGuard z licencją wieczystą).</dd>
</dl></ul>

---

#  Tarcza ![Brave][Brave] Brave lub ![Waterfox][Waterfox] Waterfox

W przypadku tarczy Brave lub Waterfox wymagane jest dodanie każdego z linków do plików ręcznie:

   ```
   https://raw.githubusercontent.com/FiltersHeroes/PolishAnnoyanceFilters/master/PPB.txt
   https://raw.githubusercontent.com/FiltersHeroes/PolishAnnoyanceFilters/master/PAF_supp.txt
   https://raw.githubusercontent.com/FiltersHeroes/PolishAnnoyanceFilters/master/PAF_tagged_internal_links.txt
   https://raw.githubusercontent.com/FiltersHeroes/PolishAnnoyanceFilters/master/PAF_pop-ups_supp.txt
   https://raw.githubusercontent.com/FiltersHeroes/PolishAnnoyanceFilters/master/PAF_push_supp.txt
   https://raw.githubusercontent.com/FiltersHeroes/PolishAnnoyanceFilters/master/PAF_scrolling_videos_supp.txt
   https://raw.githubusercontent.com/FiltersHeroes/PolishAnnoyanceFilters/master/PAF_contact_feedback_widgets_supp.txt
   https://raw.githubusercontent.com/FiltersHeroes/PolishAnnoyanceFilters/master/PAF_backgrounds_self-adv_supp.txt
   https://raw.githubusercontent.com/FiltersHeroes/PolishAnnoyanceFilters/master/PAF_comeback_titles.txt
   https://raw.githubusercontent.com/FiltersHeroes/PolishAnnoyanceFilters/master/PAF_other_elements_supp.txt
   ```

Ponieważ tracza Brave i Waterfox wciąż nie wspierają instrukcji `!#include` (a Waterfox instrukcji np. `!#if !ext_ublock`).

[uBO]: https://github.com/gorhill/uBlock/raw/master/src/img/icon_32.png
[uBO-16]: https://github.com/gorhill/uBlock/raw/master/src/img/icon_16.png
[Brave]: https://cdnjs.cloudflare.com/ajax/libs/browser-logos/73.0.0/brave/brave_32x32.png "Brave"
[Waterfox]: https://raw.githubusercontent.com/BrowserWorks/waterfox/refs/heads/current/waterfox/browser/components/blocker/content/waterfoxShield.svg "Waterfox"