# Пакет за апликацията — ПИ 06447.28.20

Прави се от `brestnik-houses` с:

    uv run python scripts/app_28_20.py

Самостоятелен е: нищо не сочи извън папката. В `brestnik-app` живее като
`public/28-20/` — Vite копира `public/` в `dist/`, както си е:

    rsync -a --delete --exclude README.md out/app/ ../brestnik-app/public/28-20/

Връзката е „Имотът ↗“ в `src/App.jsx` и `src/Gallery.jsx`. Този файл отива в
`docs/28-20-paket.md`, не в `public/`. Обратна връзка от пакета към апликацията
няма — нарочно: там са Финанси и Въпроси, които са на собственика.

## Какво има вътре

| | |
|---|---|
| `index.html` | водещата картина, числата и вратите |
| `karta.html` | живата карта: имотът, УПИ-то, отстоянията, разстоянията |
| `3d.html` | 3D на района с истински терен |
| `zhilishta.html` | кликаемият план: сграда → жилища → листове |
| `360.html`, `360-3k1p.html`, `360-2bl.html` | обиколки 360°: „6 къщи“, 3П+К със собствени стълби, 2 блока — по шест точки, снимките се теглят сцена по сцена (4096 px, 8192 на голям екран) |
| `assets/` | копия на листовете и рендерите, смалени, с ASCII имена |

Файлове:

| файл | размер |
|---|---|
| `360-2bl.html` | 16 KB |
| `360-3k1p.html` | 16 KB |
| `360.html` | 16 KB |
| `3d.html` | 83 KB |
| `assets/13v-apartament-3d-plan.jpg` | 112 KB |
| `assets/13v-apartament-3d.jpg` | 139 KB |
| `assets/13v-apartament.svg` | 47 KB |
| `assets/13v-gledki-13v.svg` | 66 KB |
| `assets/13v-kashta-kraina-3d-plan.jpg` | 102 KB |
| `assets/13v-kashta-kraina-3d.jpg` | 92 KB |
| `assets/13v-kashta-kraina.svg` | 93 KB |
| `assets/13v-mezonet-3d-plan.jpg` | 109 KB |
| `assets/13v-mezonet-3d.jpg` | 104 KB |
| `assets/13v-mezonet.svg` | 81 KB |
| `assets/13v-senki-13v.svg` | 24 KB |
| `assets/13v-situatsia-3d-planina.jpg` | 99 KB |
| `assets/13v-situatsia-3d-vhod.jpg` | 114 KB |
| `assets/13v-situatsia.svg` | 52 KB |
| `assets/gledki.svg` | 73 KB |
| `assets/k6-gledki-k6.svg` | 62 KB |
| `assets/k6-kashta-3d-plan.jpg` | 89 KB |
| `assets/k6-kashta-3d.jpg` | 89 KB |
| `assets/k6-kashta-kraina-3d-plan.jpg` | 102 KB |
| `assets/k6-kashta-kraina-3d.jpg` | 93 KB |
| `assets/k6-kashta-kraina-ogledalna-3d-plan.jpg` | 95 KB |
| `assets/k6-kashta-kraina-ogledalna-3d.jpg` | 91 KB |
| `assets/k6-kashta-kraina-ogledalna.svg` | 93 KB |
| `assets/k6-kashta-kraina.svg` | 93 KB |
| `assets/k6-kashta.svg` | 87 KB |
| `assets/k6-senki-k6.svg` | 36 KB |
| `assets/k6-situatsia-3d-planina.jpg` | 187 KB |
| `assets/k6-situatsia-3d-vhod.jpg` | 106 KB |
| `assets/k6-situatsia.svg` | 53 KB |
| `assets/k7-gledki-k7.svg` | 72 KB |
| `assets/k7-kashta-k7-3d-plan.jpg` | 87 KB |
| `assets/k7-kashta-k7-3d.jpg` | 89 KB |
| `assets/k7-kashta-k7.svg` | 84 KB |
| `assets/k7-kashta-kraina-k7-3d-plan.jpg` | 100 KB |
| `assets/k7-kashta-kraina-k7-3d.jpg` | 94 KB |
| `assets/k7-kashta-kraina-k7.svg` | 90 KB |
| `assets/k7-kashta-kraina-ogledalna-k7-3d-plan.jpg` | 92 KB |
| `assets/k7-kashta-kraina-ogledalna-k7-3d.jpg` | 93 KB |
| `assets/k7-kashta-kraina-ogledalna-k7.svg` | 90 KB |
| `assets/k7-senki-k7.svg` | 40 KB |
| `assets/k7-situatsia-3d-planina.jpg` | 96 KB |
| `assets/k7-situatsia-3d-vhod.jpg` | 107 KB |
| `assets/k7-situatsia.svg` | 55 KB |
| `assets/kade-e.svg` | 499 KB |
| `assets/pano-2bl-gradina-4096.jpg` | 1633 KB |
| `assets/pano-2bl-gradina-8192.jpg` | 5498 KB |
| `assets/pano-2bl-gradina2-4096.jpg` | 1605 KB |
| `assets/pano-2bl-gradina2-8192.jpg` | 5421 KB |
| `assets/pano-2bl-mezhdu-4096.jpg` | 1662 KB |
| `assets/pano-2bl-mezhdu-8192.jpg` | 5745 KB |
| `assets/pano-2bl-pokriv-4096.jpg` | 893 KB |
| `assets/pano-2bl-pokriv-8192.jpg` | 2957 KB |
| `assets/pano-2bl-ulitsa-4096.jpg` | 1886 KB |
| `assets/pano-2bl-ulitsa-8192.jpg` | 6281 KB |
| `assets/pano-2bl-vhod-4096.jpg` | 1470 KB |
| `assets/pano-2bl-vhod-8192.jpg` | 4978 KB |
| `assets/pano-3k1p-aleya-4096.jpg` | 1674 KB |
| `assets/pano-3k1p-aleya-8192.jpg` | 5660 KB |
| `assets/pano-3k1p-dano-4096.jpg` | 1441 KB |
| `assets/pano-3k1p-dano-8192.jpg` | 4931 KB |
| `assets/pano-3k1p-dvor-4096.jpg` | 1801 KB |
| `assets/pano-3k1p-dvor-8192.jpg` | 5871 KB |
| `assets/pano-3k1p-kraina-4096.jpg` | 1663 KB |
| `assets/pano-3k1p-kraina-8192.jpg` | 5527 KB |
| `assets/pano-3k1p-pokriv-4096.jpg` | 914 KB |
| `assets/pano-3k1p-pokriv-8192.jpg` | 3052 KB |
| `assets/pano-3k1p-vhod-4096.jpg` | 1642 KB |
| `assets/pano-3k1p-vhod-8192.jpg` | 5548 KB |
| `assets/pano-k6-aleya-4096.jpg` | 1698 KB |
| `assets/pano-k6-aleya-8192.jpg` | 5745 KB |
| `assets/pano-k6-dano-4096.jpg` | 1507 KB |
| `assets/pano-k6-dano-8192.jpg` | 5138 KB |
| `assets/pano-k6-dvor-4096.jpg` | 1997 KB |
| `assets/pano-k6-dvor-8192.jpg` | 6716 KB |
| `assets/pano-k6-kraina-4096.jpg` | 1816 KB |
| `assets/pano-k6-kraina-8192.jpg` | 6192 KB |
| `assets/pano-k6-pokriv-4096.jpg` | 900 KB |
| `assets/pano-k6-pokriv-8192.jpg` | 2956 KB |
| `assets/pano-k6-vhod-4096.jpg` | 1735 KB |
| `assets/pano-k6-vhod-8192.jpg` | 5994 KB |
| `assets/profil-teren.svg` | 23 KB |
| `assets/teren.svg` | 728 KB |
| `index.html` | 8 KB |
| `karta.html` | 317 KB |
| `zhilishta.html` | 56 KB |

## Какво НЕ влиза, нарочно

- **precedents/** — съдържат имена на физически лица — никога не се публикуват
- **open-questions.md** — вътрешни въпроси: собственост, вода, канал, ток, разрешения
- ***.blend, *.geojson, data/** — работни файлове и кешове
- **ортофото на КАИС** — не се ползва; условията искат писмено разрешение

## Какво иска мрежа

Двете карти теглят плочки от OpenFreeMap, AWS Terrain Tiles и EOX. Листовете и
рендерите са в пакета и се отварят без мрежа. `360.html` иска сървър (Chrome не пуска
локален файл в WebGL); на сайта това е даденост.
