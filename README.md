# Wydajność - sposób implementacji

Projekt zespołowy z przedmiotu **Język Go**.

Pokazujemy, jak **sposób zaimplementowania tego samego zadania w Go** wpływa na wydajność. Dla każdego scenariusza piszemy kilka wariantów, mierzymy je benchmarkami (czas, pamięć, alokacje) i wyjaśniamy, **dlaczego** jeden wariant jest szybszy od drugiego.

## Autorzy

- Jakub Morawiec (@jmorawiec)
- Jakub Urbański (@ur8an5ky)

## Zakres i granice z innymi tematami

Na liście projektów są też tematy pokrewne, więc żeby się z nimi nie dublować:

- **Robimy:** porównania różnych implementacji *w samym Go*, czyli wybór struktur danych, prealokacja, układ danych w pamięci, buforowanie, synchronizacja, implementacja hashmapy na różne sposoby (chaining z wyszukiwaniem liniowym i z drzewem czerwono-czarnym, adresowanie otwarte z linear probing, wbudowany `map`).

## Scenariusze

| # | Scenariusz | Warianty | Co tłumaczy różnicę |
|---|---|---|---|
| 1 | Sklejanie stringów | `+` w pętli, `fmt.Sprintf`, `strings.Builder` | niemutowalność stringów, liczba alokacji |
| 2 | Prealokacja | `append` od zera vs `make(…, 0, n)`; `map` bez i z podaną pojemnością | realokacje i kopiowanie przy rośnięciu |
| 3 | Wybór struktury danych | gotowe struktury - wyszukiwanie: liniowo w slice, `map`, binarnie w posortowanym slice | złożoność O(n) / O(1) / O(log n) vs stałe koszty |
| 4 | Lokalność pamięci | macierz 2D przechodzona wierszami vs kolumnami; tablica struktur vs struktura tablic | pamięć podręczna procesora (cache) |
| 5 | Odczyt pliku | czytanie bez bufora vs `bufio` | liczba wywołań systemowych |
| 6* | Wspólny licznik | `sync.Mutex`, `sync/atomic`, kanał | koszt blokad i komunikacji |
| 7 | Implementacja hashmapy | chaining z wyszukiwaniem liniowym (slice/lista), chaining z drzewem czerwono-czarnym, adresowanie otwarte (linear probing), wbudowany `map` | obsługa kolizji, złożoność operacji, lokalność pamięci |

\* Scenariusz 6 dotyka współbieżności - do potwierdzenia, czy nie wchodzi za bardzo w temat „Goroutines”.
Scenariusz 3 porównuje gotowe struktury danych, natomiast scenariusz 7 skupia się na różnych sposobach implementacji samej hashmapy.

## Struktura repozytorium

```
.
├── go.mod
├── main.go
├── README.md
├── stringi/          # 1. sklejanie stringów
├── prealokacja/      # 2. prealokacja slice'ów i map
├── wyszukiwanie/     # 3. wybór struktury danych
├── pamiec/           # 4. lokalność pamięci
├── odczyt/           # 5. odczyt pliku
├── licznik/          # 6*. wspólny licznik (do potwierdzenia)
├── hashmap/          # 7. implementacja hashmapy
└── wyniki/           # zapisane wyniki benchmarków
```

Każdy pakiet zawiera plik z wariantami (`nazwa.go`) i plik z benchmarkami (`nazwa_test.go`).

## Uruchomienie

Wymagany Go 1.24 lub nowszy (benchmarki używają `b.Loop()`).

```bash
# program główny
go run .

# wszystkie benchmarki (czas + pamięć i alokacje)
go test -bench=. -benchmem ./...

# jeden scenariusz, 10 powtórzeń, zapis do pliku
go test -bench=. -benchmem -count=10 ./stringi > wyniki/stringi.txt

# porównanie wyników ze statystyką
go install golang.org/x/perf/cmd/benchstat@latest
benchstat wyniki/stringi.txt
```

## Metodologia pomiarów

- Benchmarki z pakietu `testing` (`testing.B`) z flagą `-benchmem`.
- Każdy benchmark uruchamiany wielokrotnie (`-count=10`), wyniki analizowane narzędziem `benchstat` (średnia, rozrzut, istotność różnic).
- Kilka rozmiarów danych (np. 10, 1 000, 100 000 elementów), żeby pokazać, od kiedy dany wariant wygrywa.
- Przy wynikach zapisujemy wersję Go, procesor i system.
- Własne implementacje (szczególnie hashmapy z drzewem czerwono-czarnym) pokrywamy testami jednostkowymi potwierdzającymi poprawność.
- Dla hashmapy mierzymy osobno operacje `insert`, `get` (trafiony i nietrafiony) oraz `delete`, w tym scenariusz z dużą liczbą kolizji (np. celowo słaba funkcja haszująca), aby uwidocznić różnicę między wyszukiwaniem liniowym a drzewem czerwono-czarnym.
- Ewentualnie profilowanie `pprof` dla ciekawszych przypadków.

## Pytania

- [ ] Czy 6 scenariuszy (oraz opcjonalny 6*) po kilka wariantów to odpowiedni zakres?
- [ ] Czy scenariusz ze wspólnym licznikiem (mutex / atomic / kanał) nie pokrywa się za bardzo z tematem „Goroutines”?
- [ ] Czy pomiary przez `testing.B` + `benchstat` są wystarczające, czy wymagane jest też `pprof`?
- [ ] Czy wyniki mają być w formie wykresów / tabel, a jeśli tak, to gdzie (README, sprawozdanie, prezentacja)?
- [ ] Czy oprócz repo potrzebne jest osobne sprawozdanie?
- [ ] Czy można używać bibliotek spoza biblioteki standardowej?
- [ ] Czy prowadząca potrzebuje dostępu do repo (jeśli jest prywatne)?
