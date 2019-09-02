![Browser](https://github.com/stechy1/sparql-query-manager/blob/master/img/sparql_browser.png)

Prohlížeč se skládá ze dvou hlavních částí:
* filtrování/řazení/seskupování
* seznam dotazů

# Filtrování/řazení/seskupování
Pro filtrování dotazů slouží vstupní komponenta umístěná v horní liště. Po zadání názvu se aktualizuje seznam dotazů podle odpovídajícího filtru.

Jednotlivé dotazy lze seskupit podle:
## endpointu
![Browser](https://github.com/stechy1/sparql-query-manager/blob/master/img/sparql_browser_group_by_endpoint.png)
## tagu
![Browser](https://github.com/stechy1/sparql-query-manager/blob/master/img/sparql_browser_group_by_tag.png)

Možnosti řazení jsou:
* abecedně
* poslední spuštění
* počet spuštění
* datum vytvoření

Řadit lze dotazy `vzestupně`/`sestupně`.

V připadě, že se budou dotazy řadit jinak, než abecedně, zobrazí se informace v každém řádku s hodnotou, podle které se dotaz seřadil.

# Import dotazů
Import lze zahájit stiskem tlačítka **import**, které zobrazí na výběr, zda-li se při importu přepíše celá lokální databáze, nebo se dotazy pouze "připnou". V případě druhého způsobu se musí řešit kolize.

![Importovací dialog pro řešení kolizních dotazů](https://github.com/stechy1/sparql-query-manager/blob/master/img/sparql_browser_import.png)

# Popis ikon u položky dotazu

## Indikátor stavu dotazu
* ![Indikátor stavu dotazu - plně synchronizováno](https://material.io/tools/icons/static/icons/baseline-cloud_done-24px.svg) Dotaz je plně synchronizován
* ![Indikátor stavu dotazu - dotaz uložen pouze lokálně](https://material.io/tools/icons/static/icons/baseline-cloud_off-24px.svg) Dotaz je uložen pouze lokálně
* ![Indikátor stavu dotazu - dotaz uložen pouze v cloudu](https://material.io/tools/icons/static/icons/baseline-cloud-24px.svg) Dotaz je uložen pouze v cloudu

## Tlačítka pro upload/download
* ![Smazat dotaz z lokálního úložiště](https://material.io/tools/icons/static/icons/baseline-cloud_download-24px.svg) Uloží dotaz z cloudu do lokálního úložiště
* ![Smazat dotaz z lokálního úložiště](https://material.io/tools/icons/static/icons/baseline-cloud_upload-24px.svg) Nahraje dotaz do cloudu

## Tlačítka pro smazání
* ![Smazat dotaz z lokálního úložiště](https://material.io/tools/icons/static/icons/baseline-delete_forever-24px.svg) Smaže dotaz pouze z lokálního úložiště
* ![Smazat dotaz z cloudu](https://material.io/tools/icons/static/icons/baseline-cloud_done-24px.svg) Smaže dotaz pouze z cloudu
