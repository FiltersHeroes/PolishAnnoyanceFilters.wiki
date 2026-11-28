Niestety nie zawsze w uBlock Origin jest do stworzenia filtr, który zatrzyma automatycznie odtwarzające się filmiki (ani tym bardziej AdBlock/ABP - możliwości użycia spinnetów są tam ograniczone). Zazwyczaj kod odtwarzacza wymaga analizy czy da radę zatrzymać autoodtwarzanie np. skryptlet `set-constant`, `abort-on-property-read`, `remove-attr` lub `json-prune`. 

Z nowym stabilnym uBlock Origin 1.61.0+ można próbować blokady multimediów ustawionej np. na około 931 MiB (1000000 KiB): https://github.com/gorhill/uBlock/wiki/Per-site-switches#no-autoplay.

Przykłady jak tworzyć i działają skryptlety:

> * [AdguardTeam/Scriptlets/.../#set-constant](https://github.com/AdguardTeam/Scriptlets/blob/master/wiki/about-scriptlets.md#set-constant), [gorhill/uBlock/wiki/Resources-Library#setjs-](https://github.com/gorhill/uBlock/wiki/Resources-Library#setjs-)
>
> * [AdguardTeam/Scriptlets/.../#remove-attr](https://github.com/AdguardTeam/Scriptlets/blob/master/wiki/about-scriptlets.md#remove-attr), [gorhill/uBlock/wiki/Resources-Library#rajs-](https://github.com/gorhill/uBlock/wiki/Resources-Library#rajs-)
>
> * [AdguardTeam/Scriptlets/.../#json-prune](https://github.com/AdguardTeam/Scriptlets/blob/master/wiki/about-scriptlets.md#json-prune), [gorhill/uBlock/wiki/Resources-Library#json-prunejs-](https://github.com/gorhill/uBlock/wiki/Resources-Library#json-prunejs-)
>
> * [https://help.adblockplus.org/adblock-plus-help-center/snippet-filters-tutorial](https://help.adblockplus.org/adblock-plus-help-center/snippet-filters-tutorial "dawne: &#10;&#10;https://help.eyeo.com/adblockplus/snippet-filters-tutorial, &#10;https://help.adblockplus.org/hc/en-us/articles/1500002338501")

Są co prawda zarówno w Firefoksie, jak i niektórych Chromium ustawienia, które pozwalają pozbyć się tego problemu, ale nie zawsze są skuteczne np.: 
* nie działają wszędzie,
* czasami potrafią w ogóle zepsuć odtwarzanie filmików.

<details> <summary> Kiedyś były rozszerzenia (teraz trudno polecić jakieś): </summary>

* W przypadku Firefoksa:

   - Było [FlashStopper](https://addons.mozilla.org/pl/firefox/addon/flashstopper/) (nie sugerujcie się nazwą, gdyż działało one również w przypadku HTML5).

  - Ze znanych dodatków w oficjalnym sklepie zostały [Disable AutoPlay - "Click to play"](https://addons.mozilla.org/pl/firefox/addon/disableautoplay/) i [Disable HTML5 Autoplay](https://addons.mozilla.org/pl/firefox/addon/disable-autoplay/) (oba dawno nieaktualizowane, należy zignorować wersje "`resigned1`", gdyż to nie autorzy dodatków je wydali na przełomie kwietnia 2024, a Moz://a<sup>[[1]](#info-1)</sup><sup>[[4]](#info-4)</sup> - zalecane jest używać rozwijany dodatek, by nie wpływał negatywnie na wydajność strony/Firefoksa).

  - Niektórzy próbują portować AutoPlayStopper wydawany dla Chromium np. „Halt VideoAutoplay” z 2019.

* W przypadku Chrome/Chromium (np. Vivaldiego, Edge, Opery 76+<sup>[[2]](#info-2)</sup>, Brave) było [AutoplayStopper](https://chrome.google.com/webstore/detail/autoplaystopper/ejddcgojdblidajhngkogefpkknnebdh) (MV2, twórca nie planuje za bardzo migracji do MV3).

  - Fani starszej Opery 15 – 76.0.3995.0<sup>[[3]](#info-3)</sup> na Chromium/Blink (nie Presto) musieli korzystać np. z rozszerzenia [Extension source viewer](https://addons.opera.com/pl/extensions/details/extension-source-viewer/), by zainstalować [AutoplayStopper](https://chrome.google.com/webstore/detail/autoplaystopper/ejddcgojdblidajhngkogefpkknnebdh) z _Chrome Web Store_, musieli też niestety ręcznie sprawdzać czy jest aktualizacja dodatku (CRX Viewer nie zapewnia automatycznej aktualizacji) - nowsza Opera (76+) zniosła restrykcję instalacji taką metodą.

</details>

Natomiast jeżeli macie AdGuarda, to również możecie skorzystać z tych rozszerzeń lub zgłosić sprawę formularzem do ich zespołu https://agrd.io/report (zgłoszenie powinno zapisać się w repozytorium https://github.com/AdguardTeam/AdguardFilters/issues) - wtedy ekipa AdGuard rozważy czy naprawiać problem z autoodtwarzaniem (przy braku innych ważniejszych zgłoszeń) lub czy da się bez szkody dla witryny (nienadające się do stosowania globalnie).

---

**Przypisy:**

<a id="info-1"></a>[1]: Moz://a namieszała w datach starych dodatków https://discourse.mozilla.org/t/the-resigning-of-old-add-ons/129810

<a id="info-2"></a>[2]: wydanie **76.0.4009.0** https://blogs.opera.com/desktop/changelog-for-76/ 

<a id="info-3"></a>[3]: breaking news https://techdows.com/2020/12/opera-gets-native-chrome-web-store-extensions-installation-support.html (https://blogs.opera.com/desktop/changelog-for-74/)

<a id="info-4"></a>[4]: Powiadomienie e-mail od Moz://i o starych dodatkach https://www.camp-firefox.de/forum/thema/137809-hinweis-upgrade-add-on-signaturen-f%C3%BCr-firefox-127/

