# City Poster Studio — plakát s mapou

Tato windowsová aplikace mění město v plakát ulic, který lze pověsit na zeď. Čerpá z reálných dat o ulicích, vodě, parcích a železnicích: ulice jsou odstupňovány podle tříd, voda a parky dostávají barvy a na papíře je název města, země a souřadnice. Šestnáct pečlivě laděných šablon dává stejným ulicím šestnáct nálad — od severského minimalismu po modrobílý porcelán, od tuše po neonovou noc. Prohlížení, náhled a úpravy jsou zdarma; export vyžaduje měsíční předplatné, které lze kdykoli zrušit. Plakáty se vykreslují ve vašem počítači.

## Rychlý start

1. **Najděte město**: zadejte název (např. Šanghaj, Paris) a vyberte výsledek. Offline databáze obsahuje asi 34 tisíc měst a přijímá i čínské názvy a aliasy.
2. **Vyberte styl**: porcelán, vintage, akvarel, sakura, zimní sníh, novoroční červeň a další — stačí jedno kliknutí a režim plakátu ukazuje výsledek kdykoli.
3. **Vyjměte mapu**: v režimu mapy posouvejte a přibližujte, dokud nevyberete pár ulic, které chcete nakreslit; jezdec „Upravit rozsah" jemně doladí rozpětí v terénu.
4. **Exportujte**: PNG / PDF / SVG, vše v tiskové kvalitě. Bez předplatného má PNG vodotisk; po předplatném získáte obrázky v plném rozlišení a vektorové soubory bez vodotisku.

## Režim mapy a režim plakátu

Režim mapy slouží k nalezení místa a vyjmutí rozsahu: posouvejte a přibližujte jako na běžné mapě. Režim plakátu ukazuje hotový výsledek — poměr stran papíru, barvy a text se aktualizují okamžitě. Změna v kterémkoli režimu se projeví na plakátu hned a přepínání neztrácí stav.

Šipky vlevo v záhlaví okna fungují jako tlačítka zpět/dopředu v prohlížeči: **Alt+←** a **Alt+→**, případně postranní tlačítka myši. Znovu otevřená stránka si ponechává stav, v jakém jste ji opustili.

## Šablony stylů

Šestnáct šablon, každá s vlastní paletou, vrstvami a rámečkem: severský minimalismus, noir se zlatem, půlnoční modř (zdarma); blueprint, vintage, akvarel, růžová upomínka, tuš, novoroční červeň, modrobílá porcelán, neonová noc, Morandi, zimní sníh, jarní sakura, cinabar se zlatem, Bauhaus (odemčeno po předplatném).

Šablona určuje tloušťku a barvy čar, odstíny vody a zeleně a tvar rámečku. Jednotlivé změny barev v panelu vrstev přepisují výchozí hodnoty šablony. Přepnutí šablony neztratí vybrané místo ani rozsah.

## Formáty papíru

| Papír | mm | Papír | mm |
| --- | --- | --- | --- |
| A4 | 210×297 | A1 | 594×841 |
| A3 | 297×420 | A0 | 841×1189 |
| A2 | 420×594 | 50×70 | 500×700 |

Lze také zadat vlastní rozměr od 50 do 2000 mm. Papír určuje poměr stran plakátu a fyzickou velikost PDF; exporty PNG mají 1500 nebo 3000 pixelů na šířku. Malý papír s velkým rozsahem dává velmi husté čáry — než se rozhodnete, podívejte se na náhled plakátu.

## Měřítko a rozpětí v terénu

Měřítko = šířka papíru ÷ šířka v terénu. A2 zachycující 21 km se tiskne přibližně v měřítku 1:50 000; při 1:500 pokrývá stejný A2 jen 210 m a ulice vypadají výrazně tlustší. Nejmenší rozsah v aplikaci je 1 km.

Měřítko tedy není číslo, které byste zadávali — vyplývá z vyjmutého rozsahu a zvoleného papíru. Pro celé město rozsah zvětšete, pro texturu několika ulic zmenšete. Dlaždice pocházejí z dat úrovní z12–z14; větší přiblížení nevytvoří detaily, které mapa neobsahuje.

## Vrstvy a barvy

Pozadí, voda, zeleň, budovy, železnice a každá třída cest lze samostatně přebarvit a zobrazit či skrýt; škálování tloušťky čar upraví všechny cesty najednou. Časté volby: skrýt budovy pro čistší list, nechat jen hlavní cesty pro výraznější rytmus nebo odlišit barvu vody od tónu papíru.

## Název a text

Název, podnázev, souřadnice a datum lze upravit. Název města a země pocházejí standardně z výsledku hledání, souřadnice ze středu vybrané oblasti. Vlastní text mění jen typografii, nikoli samotnou mapu.

## Předplatné a vodotisk

Dokud si nepořídíte předplatné, má náhled plakátu dlažkový vodotisk a export souborů (PNG 1500/3000 px a vektorové PDF) je uzamčen; předplatné vodotisk odstraní a export uvolní. Hledání měst, prohlížení mapy, vyjímání rozsahu, přepínání šablon a úprava vrstev zůstávají vždy zdarma — předplatné se týká jen vodotisku náhledu a exportu. Spravuje se přes Microsoft Store; aplikace sama neukládá žádné účty ani hesla.

## Časté otázky

**Město se nenašlo?** Databáze názvů pochází z GeoNames — zkuste anglický nebo romanizovaný název. Velmi malá města možná nejsou mezi asi 34 tisíci záznamy.

**PDF neodpovídá papíru?** PDF se vytváří ve fyzické velikosti zvoleného papíru. Tiskněte s „Skutečná velikost / 100 %", ne s „Přizpůsobit stránce".

**Změna barvy se neprojevila?** Jednou přepněte styl pro synchronizaci — přepnutí šablony překreslí celý plakát s aktuálním nastavením vrstev.

## Zdroje dat a poděkování

Ulice, voda a zeleň pocházejí od přispěvatelů **OpenStreetMap**, zpřístupněné přes službu dlaždic **OpenFreeMap**; názvy měst a souřadnice z offline databáze **GeoNames** (CC BY 4.0). Při používání se na vyžádání stáhne několik veřejných dlaždic a uloží do místní vyrovnávací paměti s limitem velikosti; nic se neodesílá na server. Samotná aplikace neshromažďuje data, nemá účty ani telemetrii.

Potřebujete pomoc? Napište na **gaqo@outlook.com**.
