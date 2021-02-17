# Vitorlás iránytű

A projekt Pali kollégám megrendelésére készült, aki egy saját készítésű navigációs eszközt szeretne építeni a vitorláshajójára. A "Vitorlás iránytű" feladata, hogy az előre betáplált cél-irány és a mért haladási irány közötti eltérést kiszámolja. A betáplált és a mért adat az északi iránytól való eltérést reprezentálja fokban megadva. Pl. ha a cél délkeleti irányban van, akkor 135 fokot kell beállítani. A mért irány hasonlóan működik: ha dél felé halad a hajó, akkor a mért irány 180 fok. A két irány közötti eltérés ismerete az egyik legfontosabb adat a hajó navigátora számára. A saját készítésű navigációs eszköz egyik modulja ezt az értéket (és az érték előjelét) számítja ki. A "Vitorlás iránytű" kódja ennek egy megoldása. A számítás eredménye minden esetben a két irányvektor által bezárt kisebbik szög, tehát az eredmény abszolutértéke sohasem nagyobb 180 foknál.

A kód lényegi része az alábbi számítás.
~~~ino
if (abs(mertIrany - beallitottIrany) > 180) {
    elteres = mertIrany - beallitottIrany - (360 * (abs(mertIrany - beallitottIrany) / (mertIrany - beallitottIrany)));
}
else elteres = mertIrany - beallitottIrany;
~~~

A két irányvektor többféle elrendezésben állhat egymáshoz képest. Összességében azonban elmondható, hogy szinte minden állásban jó eredményt ad az egyszerű `elteres = mertIrany - beallitottIrany` kivonás. Ez alól csak az jelenti a kivételt, amikor a két vektor által bezárt kisebbik szög "érinti" az északi irányt, azaz a nulla fokot. (Például ha a mert irány 350 fok a beállított irány pedig 15 fok.) Ebben az esetben a két forgásszög különbsége nagyobb 180 foknál ezért szükség van korrekcióra:

- ha nagyobb +180 foknál, akkor ki kell vonni belőle 360 fokot.
- ha kisebb -180 foknál, akkor hozzá kell adni 360 fokot.

Ezt lehet elérni a képlet `- (360 * (abs(mertIrany - beallitottIrany) / (mertIrany - beallitottIrany)))` részével.