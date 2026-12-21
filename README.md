# BM King Kebab — strona (Sacharowa 45A, Łódź Widzew)

Statyczna strona (HTML/CSS/JS, bez builda). Wystarczy wgrać **cały folder** (razem z `img/` i `fonts/`) na Netlify lub GitHub Pages.

## Tryb demo (na spotkanie z właścicielem)
Dodaj `?demo` do adresu (np. `.../index.html?demo`). Pokaże się:
- żółty pasek „TRYB DEMO”,
- elementy do weryfikacji z przerywaną ramką (wyróżnienia „TOP 7 KebabRank”, „Orły Gastronomii”),
- notatki robocze (zdjęcie poglądowe, uwagi o cenach i gramaturach).

Bez `?demo` klient widzi czystą stronę, bez niezweryfikowanych wyróżnień.

## Do ustalenia z właścicielem
- [ ] Zdjęcia (obecne są poglądowe) — podmienić `img/hero-kebab.*`, `img/kapsalon.*`, `img/og-image.jpg`
- [ ] Menu, ceny, gramatury (tablica `MENU` i `SIZES` w `index.html`)
- [ ] Dowody na wyróżnienia (KebabRank, Orły Gastronomii) — jeśli są, usuń klasę `unverified`
- [ ] Prawdziwe opinie i zgoda na cytowanie
- [ ] Docelowa domena: zmień adres w `canonical`, `og:*`, JSON-LD, `robots.txt`, `sitemap.xml`
- [ ] Dane administratora w polityce prywatności (firma, NIP)
