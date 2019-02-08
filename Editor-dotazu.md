# Editor dotazu
![Nastavení názvu](https://github.com/stechy1/sparql-query-manager/blob/master/img/sparql_edit_query.png)

Editor dotazu slouží jednak k editování všech vlastností, kterými dotaz disponuje:
* název
* endpoint
* popis
* tagy
* obsah
* parametry

Dále slouží ke spouštění dotazů.

## Úprava hodnot
Vybrané vlastnosti: název, endpoint, popis a parametry lze editovat dvojitým kliknutím na obrázek malé tuštičky. Po poklepání se zobrazí editační okno, do kterého je možné zapsat novou hodnotu. Enterem, nebo stisknutím tlačítka "uložit" se nová hodnota připraví na uložení. Od této doby se spustí časovač, který ve výchozím nastavení trvá 3 vteřiny. Průběh je vidět v horní části obrazovky (nabíhající oranžový proužek). Po této době se veškeré změny zapíší do paměti prohlížeče.

![Nastavení názvu](https://github.com/stechy1/sparql-query-manager/blob/master/img/sparql_edit_name.png)
![Nastavení názvu](https://github.com/stechy1/sparql-query-manager/blob/master/img/sparql_edit_name_error.png)

Pro okamžité uložení slouží tlačítko v pravém spodním rohu. V případě, že časovač již běží, přeruší se běh a vše se okamžitě uloží.

## Nastavování parametrů
U parametrů je situace poněkud komplikovanější. Parametry se odvozují z dotazu. Při změně dotazu (v případě přidání/odebrání parametru) je potřeba nejdříve stisknout tlačítko "aktualizovat". Tím se naleznou nové parametry a staré se označí, že budou při uložení dotazu vymazány. Tlačítkem uložit se uloží veškeré změny stejný způsobem, který je popsaný výše.