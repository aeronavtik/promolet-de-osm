# TieferPreis.de OSM export (Deutschland)

Wöchentlicher Export von Filialen deutscher Handelsketten aus OpenStreetMap für den [Filialfinder](https://tieferpreis.de/filialen/)
von [TieferPreis.de](https://tieferpreis.de/): Supermärkte, Discounter, Drogerien, Bau- und Möbelmärkte, dazu Einkaufszentren und
Orientierungspunkte. Die Dateien liegen auf GitHub Pages im Format einer Overpass-API-Antwort. Daten © OpenStreetMap-Mitwirkende, ODbL.

Еженедельная выгрузка из OpenStreetMap для [карты магазинов](https://tieferpreis.de/filialen/) сайта TieferPreis.de: магазины немецких
сетей (список — `chains.json`), торговые центры и ориентиры (вокзалы, автовокзалы, рынки, ратуши, больницы, почта, церкви, музеи).

Раз в неделю, в субботу вечером (запасной запуск — во вторник), GitHub Actions скачивает выгрузку Германии с [Geofabrik](https://download.geofabrik.de/europe/germany.html) (~4,9 ГБ), отбирает нужные объекты
утилитой [osmium](https://osmcode.org/osmium-tool/), обрезает по официальной границе, `build.php` пишет файлы в формате ответа Overpass API
(`food.json`, `other.json`, `places.json`, `meta.json`) и публикует их на GitHub Pages. Магазинам без номера дома дописывается адрес здания.

Если объектов подозрительно мало (продуктовых меньше 18 000 или прочих меньше 8 000), выгрузка не публикуется и на Pages остаются прежние файлы.

Список сетей меняется в коде сайта: `app/Stores/Import/Seed.php` → `php docs/osm-export-de/chains.php` → `chains.json` сюда.
В `meta.json` поле `missed` — самые частые бренды вне списка.

Данные © участники [OpenStreetMap](https://www.openstreetmap.org/copyright), лицензия ODbL.
