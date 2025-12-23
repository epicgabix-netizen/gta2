 GTA2 (epicgabix-netizen/gta2)

Krótki opis
----------
Krótki opis projektu — napisz tutaj, czym jest repozytorium (np. port, mod, reimplementacja, narzędzie do analizy itp.).

Przykład:
> Reimplementacja/port gry GTA2 w [język/technologia]. Projekt zawiera źródła, skrypty budowania oraz instrukcje uruchomienia.

Spis treści
----------
- [Wymagania](#wymagania)
- [Instalacja](#instalacja)
- [Uruchomienie](#uruchomienie)
- [Budowanie](#budowanie)
- [Struktura repozytorium](#struktura-repozytorium)
- [Wkład / Contributing](#wkład--contributing)
- [Licencja](#licencja)
- [Kontakt](#kontakt)

Wymagania
---------
Wypisz tutaj wymagane narzędzia i wersje, np.:
- Git
- Kompilator (gcc/clang, MSVC) lub środowisko (Node.js, Python 3.x)
- Biblioteki zewnętrzne (SDL2, OpenGL itp.)
- System operacyjny (Linux / Windows / macOS)

Instalacja
----------
Szybkie polecenia do sklonowania repo i przygotowania środowiska:

```bash
git clone https://github.com/epicgabix-netizen/gta2.git
cd gta2
# instrukcje instalacji zależności, np.:
# sudo apt install build-essential libsdl2-dev
```

Budowanie
--------
Opis kroku po kroku jak zbudować projekt. Przykład:

```bash
# przykład systemu z make
mkdir build
cd build
cmake ..
make -j$(nproc)
```

Jeżeli projekt nie wymaga budowania — opisz, jak przygotować pliki (np. skopiować zasoby z oryginalnej gry).

Uruchomienie
-----------
Jak uruchomić program po zbudowaniu lub jak odpalić demo:

```bash
# przykład
./bin/gta2
# lub
python3 run.py
```

Opcje uruchomieniowe:
- `--help` — lista dostępnych opcji
- `--data PATH` — ścieżka do zasobów gry

Struktura repozytorium
----------------------
Krótki opis najważniejszych folderów i plików:

- /src — źródła programu
- /assets — zasoby (grafika, dźwięki) (jeśli są)
- /docs — dokumentacja
- /build — katalog build (ignorować w repo)
- README.md — ten plik

Wkład / Contributing
-------------------
Jeżeli chcesz, aby inni uczestniczyli:
- Otwieraj issues z opisem problemu/zmiany
- Twórz PRy na branch `main` lub `develop`
- Dodaj opis zmian i instrukcje testowe
- Uruchamiaj testy lokalnie przed PR (jeśli są)

Przykładowy workflow:
1. Fork repo
2. Utwórz branch: `git checkout -b feature/nazwa-funkcji`
3. Zrób commit i PR

Licencja
--------
Dodaj tutaj informację o licencji, np.:

```
MIT License
See LICENSE file for details.
```

Kontakt
-------
Twoje imię / nick: epicgabix-netizen  
E-mail: <tutaj_tutaj@example.com> (opcjonalnie)

Dodatkowe uwagi
---------------
- Wstaw tutaj linki do stron, buildów CI, badge'ów itp.
- Jeśli projekt wymaga plików z oryginalnej gry (np. plików binarnych/zasobów), napisz jak je uzyskać i gdzie je umieścić.
