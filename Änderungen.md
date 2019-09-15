Die wichtigsten Änderungen und wo sie vorgenommen werden können:

## Allgemein

| Änderung | File(s) | Vorgehen |
| --- | --- | --- |
| Farben | tailwind.config.js | eigene Farben erweitern das Theme, theme/extend/colors |
| Fusszeile | components/common/FooterContent.vue | Logos, Copyright und Links direkt im Code |
| Navigationsbuttons | components/common/PageNavBtn.vue | erhält Link, Icon (prev oder next) und Farbe als Props |

## Startseite

| Änderung | File(s) | Vorgehen |
| --- | --- | --- |
| Titelbild | pages/index.vue | imgUrl in script/data |
| Titel/Untertitel | lang/_sprache_.js | Keys siteTitle und siteSubTitle |
| Daten Infografik | components/home/HomeInfo.vue | Zahlen in script/data |

## Einleitung, Fazit, Empfehlungen, Quellen, Impressum

| Änderung | File(s) | Vorgehen |
| --- | --- | --- |
| Titelbild | pages/_url_.vue | headerImg in script/data |

## Länderseiten

| Änderung | File(s) | Vorgehen |
| --- | --- | --- |
| Titelbild | pages/_url_.vue | headerImg in script/data |
| Länder-Facts | pages/_url_.vue | iconData in script/data, schmale Leerzeichen (thinsp) als Tausendertrennzeichen |
| Tabellendaten | assets/data/exports-gdp/_country_.json | Quelle, Beschreibung (alle Sprachen) und Daten in File |
| Bilder in Slideshow | pages/_url_.vue | sliderImages in script/data |
| Bilder zu Unterkapiteln | assets/data/contents.json | imgPath (Länderseite), imgThumbnail (Startseite Kapitelübersicht) |
| Interviews | pages/_url_.vue | VideoCard Komponenten, type: "interview", Name, imgSrc, und Video-ID von Switch Tube |
| Fazit-Video | pages/_url_.vue | VideoCard Komponenten, type: "conclusion", Name, imgSrc, und Video-ID von Switch Tube |
| Karte | pages/_url_.vue | iframe mit Klassen w-full und h-104, Link zu Google MyMaps Karte |

## Tagebuch

| Änderung | File(s) | Vorgehen |
| --- | --- | --- |
| Tagebuch-Facts | components/HeaderIcons.vue | Zahlen hardcoded im zweiten Abschnitt |
| Länder-Karten | components/journal/_sprache_/Journal.vue | JournalCard Komponente, Props: country, fromDay, fromMonth, toDay, toMonth |
| Tagebuch-Registerkarte | components/journal/_sprache_/Journal.vue | JournalCardItem Komponente, Props: weekday, day, month, country |