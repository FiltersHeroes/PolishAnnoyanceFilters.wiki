Niestety nie zawsze w uBlock Origin jest do stworzenia filtr, który zatrzyma automatycznie odtwarzające się filmiki (ani tym bardziej AdBlock/ABP - możliwości użycia spinnetów są tam ograniczone). Zazwyczaj kod odtwarzacza wymaga analizy czy da radę zatrzymać autoodtwarzanie np. skryptlet `set-constant`, `abort-on-property-read`, `remove-attr` lub `json-prune`.

> * [AdguardTeam/Scriptlets/.../#set-constant](https://github.com/AdguardTeam/Scriptlets/blob/master/wiki/about-scriptlets.md#set-constant), [gorhill/uBlock/wiki/Resources-Library#setjs-](https://github.com/gorhill/uBlock/wiki/Resources-Library#setjs-)
>
> * [AdguardTeam/Scriptlets/.../#remove-attr](https://github.com/AdguardTeam/Scriptlets/blob/master/wiki/about-scriptlets.md#remove-attr), [gorhill/uBlock/wiki/Resources-Library#rajs-](https://github.com/gorhill/uBlock/wiki/Resources-Library#rajs-)
>
> * [AdguardTeam/Scriptlets/.../#json-prune](https://github.com/AdguardTeam/Scriptlets/blob/master/wiki/about-scriptlets.md#json-prune), [gorhill/uBlock/wiki/Resources-Library#json-prunejs-](https://github.com/gorhill/uBlock/wiki/Resources-Library#json-prunejs-)
>
> * [https://help.adblockplus.org/hc/en-us/articles/1500002338501](https://help.adblockplus.org/hc/en-us/articles/1500002338501 "dawne: https://help.eyeo.com/adblockplus/snippet-filters-tutorial")

Są co prawda zarówno w Firefoksie, jak i Chromium ustawienia, które pozwalają pozbyć się tego problemu, ale nie są zbyt skuteczne, nie działają wszędzie i czasami potrafią w ogóle zepsuć odtwarzanie filmików.

Jednakże na szczęście są od tego osobne rozszerzenia:
* W przypadku Firefoksa:

   - Było [FlashStopper](https://addons.mozilla.org/pl/firefox/addon/flashstopper/) (nie sugerujcie się nazwą, gdyż działało one również w przypadku HTML5).

  - Z dodatków w oficjalnym sklepie zostały [Disable AutoPlay - "Click to play"](https://addons.mozilla.org/pl/firefox/addon/disableautoplay/) i [Disable HTML5 Autoplay](https://addons.mozilla.org/pl/firefox/addon/disable-autoplay/) (oba dawno nieaktualizowane - zalecane używać rozwijany dodatek by nie wpływał negatywnie na wydajność strony/Firefoksa).

  - Niektórzy próbują portować AutoPlayStopper wydawany dla Chromium np. Halt VideoAutoplay z 2019.

* W przypadku Chrome i Chromium (np. Vivaldiego, Edge, Opery 76+<sup>[1]</sup>, Brave) jest [AutoplayStopper](https://chrome.google.com/webstore/detail/autoplaystopper/ejddcgojdblidajhngkogefpkknnebdh).

  - Fani starszej Opery 14 – 76.0.3995.0<sup>[2]</sup> na Chromium/Blink (nie Presto) będą musieli skorzystać z rozszerzenia [Extension source viewer](https://addons.opera.com/pl/extensions/details/extension-source-viewer/), by zainstalować [AutoplayStopper](https://chrome.google.com/webstore/detail/autoplaystopper/ejddcgojdblidajhngkogefpkknnebdh) z _Chrome Web Store_, muszą też niestety ręcznie sprawdzać czy jest aktualizacja dodatku (CRX Viewer nie zapewnia automatycznej aktualizacji) - nowsza Opera (76+) zniosła restrykcję instalacji taką metodą.

Natomiast jeżeli macie AdGuarda, to również możecie skorzystać z tych rozszerzeń lub zgłosić sprawę na https://github.com/AdguardTeam/AdguardFilters/issues lub formularzem https://agrd.io/report - wtedy ekipa AdGuard rozważy czy naprawiać problem z autoodtwarzaniem i czy da się bez szkody dla witryny.

---

[1]: wydanie **76.0.4009.0** https://blogs.opera.com/desktop/changelog-for-76/ 

[2]: breaking news https://techdows.com/2020/12/opera-gets-native-chrome-web-store-extensions-installation-support.html (https://blogs.opera.com/desktop/changelog-for-74/)
