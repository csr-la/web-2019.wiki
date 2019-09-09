Die folgende Auflistung zeigt alle relevanten Verzeichnisse/Dateien.

***

## assets

**assets/css/tailwind.css**  
Import der Tailwind Styles, Custom-Styles für Vue.js/Nuxt.js Transitions

**assets/data/exports/_country_.json**  
JSON-Files für Export-Tabellen auf Länderseiten

**assets/data/gdp/_country_.json**  
JSON-Files für BIP-Tabellen auf Länderseiten

**assets/data/contents.json**  
JSON-File für Titel/Bilder der Unterkapitel aller Länder, unter anderem für Kapitel-Filter auf Startseite

***

## components

**components/ContentBaseLayout.vue**  
Grundgerüst für alle Seiten ausser "Home" und "Tagebuch"  
Setup der Paragraph-/Tabellen-Nummerierung für alle Seiten

**components/HeaderIcons.vue**  
Info-Icons in Titelbild auf Länderseiten und Tagebuch

**components/ImageHeader.vue**  
Titelbild für alle Seiten ausser "Home"

**components/ImageSlider.vue**  
Bildergalerie für Länderseiten und Tagebuch (Argentinien)

**components/SideTable.vue**  
Tabellen für Länderseiten

**components/VideoCard.vue**  
Video-Interviews auf Länderseiten

### components/common

**components/common/FloatingMenu.vue**  
Inhalt, Funktionalität und Darstellung des Hauptmenüs

**components/common/FooterContent.vue**  
Logos, Link zu Quellen/Impressum, Copyright und Sprachwahl

**components/common/IconBase.vue**  
Utility-Component für das Einbinden von Icons

**components/common/PageNavBtn.vue**  
Vor-/Zurück-Navigationsbuttons

**components/common/ScrollToTop.vue**  
Scroll-Top Button, erscheint nach Herunterscrollen

### components/contents

**components/contents/_page_/_language_/_chapter_.vue**  
Inhalt des jeweiligen Landes/Unterkapitels in der jeweiligen Sprache

### components/home

**components/home/HomeInfo.vue**  
Interaktive Karte mit Infos zu Ländern, Länderdaten und Kalkulationen der Balken

**components/home/ImageHomeHeader.vue**  
Fullpage Hintergrundbild mit Text auf Startseite

### components/icons

**components/icons/_IconName_.vue**  
Rohe SVG-Elemente optimiert für eine 24x24 View Box

### components/journal

**components/journal/JournalCard.vue**  
Aufklappbarer Container mit Angabe des Landes und der Zeitspanne

**components/journal/JournalCardItem.vue**  
Tagebucheintrag als "Registerkarte" mit Datum und Ort

***

## lang

**lang/_language_.js**  
Übersetzungsfiles für die Verwendung in pages/components

***

## layouts

**layouts/default.vue**  
Grundlayout für Elemente, welche auf allen Seiten identisch sind  
Custom-CSS für alle Seiten