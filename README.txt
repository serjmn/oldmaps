Старые карты · Маалот–Акко — офлайн-приложение (PWA)

Файлы: index.html, sw.js, manifest.webmanifest, icon.svg
Нужен HTTPS (иначе на телефоне не будет ни GPS, ни офлайна).

Быстрый способ — Netlify Drop:
  1) https://app.netlify.com/drop  → перетащить папку целиком
  2) открыть ссылку на телефоне в Chrome → меню → «Добавить на главный экран»

Или GitHub Pages:
  репозиторий → загрузить 4 файла → Settings → Pages → Branch: main / root

В поле:
  1) Дома по Wi-Fi: кнопка «↓» → Скачать (по умолчанию ~180 МБ: 1:20 000, PEF 1870-х, римская карта)
  2) Пролистать нужные места на OSM/спутнике — они кешируются сами
  3) Нарисовать запретные зоны (сверяясь с GovMap, слой 246737)
  4) Без интернета: карты из памяти, GPS, метки, трек, предупреждение о зоне

Источники тайлов: Palestine Open Maps (Survey of Palestine 1940-х, PEF 1870-х, RAF 1940-х),
DARE (Univ. of Gothenburg), OpenStreetMap, Esri World Imagery.

Данные древних слоёв (папка data/, работают офлайн):
  roman_roads.geojson     — римские дороги, Itiner-e (itiner-e.org), CC BY 4.0
  crusader_sites.geojson  — замки/города/башни крестоносцев, Crusader Atlas, CC BY 4.0
  crusader_routes.geojson — пути крестоносцев, Crusader Atlas, CC BY 4.0
  ancient_places.geojson  — античные места, Pleiades (pleiades.stoa.org), CC BY 3.0
