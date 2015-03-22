<h3 align="center">VEEBIRAKENDUSE OPTIMEERIMINE</h3>

Meie veebirakenduse optimaalsust hindasime Google PageSpeed ja Pingdomi abil. Google PageSpeedi järgi oli algne hinne 83/100, Pingdomi kahjuks ei mäleta (Viki süü).

Mõlema veebilehe tulemuste põhjal tuli välja, et kõige rohkem vajas tähelepanu _leverage browser caching_, seda eelkõige selle pärast, et kasutame palju pilte (nupud, logod). Selle parandamiseks lisasime .htaccess faili n-ö _expire dates_ pilditüüpidele, JavaScripti failidele ning CSSile.

Teine probleemne koht oli _render-blocking JavaScript_. Lisasime hetkel _external_ JavaScript failidele _async_, kuhu võimalik. **Viki kommenteerib:** Leidsin [sellise koha](http://www.feedthebot.com/pagespeed/defer-loading-javascript.html), kus soovitab ühte skripti HTMLi sisse panna. See pidi parim variant olema _external_ JavaScript failide korral, kui seda allikat usaldada. Samas siis vist pole lahusust, nii et hetkel ei teinud niiviisi.

Veel üks soovitus Google PageSpeedi poolt oli pildifaile optimiseerida. Seda ei teinud, sest üldiselt pole olnud probleeme sellega, et pildid laeksid kaua. Lisaks pildifailid polegi nii suured. Seega seda parandust võib kunagi teha kui väga vaja.

Peaksime samuti minimeerima JavaScripti failide arvu. Pingdom soovitas JavaScripti faile ühendada. 

Google PageSpeed lõplik hinne 90/100 ja Pingdomi 88/100. Pingdomis võttis hinnet alla Facebookiga seotud _redirect chain_ ja üldse igasugused Facebooki nupu ja sisse logimisega seotud asjad. Ei leidnud praegu mingit tarka viisi, et sellest probleemist lahti saada, lihtsalt õnnelikud, et Facebooki _log in_ lõpuks töötab!