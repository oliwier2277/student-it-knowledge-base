
# UKOS – Bash Cheatsheet

## Podstawowe polecenia

| Polecenie | Przykład | Opis |
|---|---|---|
| pwd | `pwd` | Pokazuje aktualną ścieżkę. |
| ls | `ls -la` | Wyświetla pliki, również ukryte. |
| cd | `cd docs/ukos` | Przechodzi do katalogu. |
| cd .. | `cd ..` | Przechodzi do katalogu nadrzędnego. |
| mkdir | `mkdir -p docs/ukos` | Tworzy katalogi. |
| touch | `touch bash.md` | Tworzy pusty plik lub aktualizuje jego czas modyfikacji. |
| cp | `cp bash.md bash-backup.md` | Kopiuje plik. Opcja -r pozwala kopiować katalogi. |
| mv | `mv bash-backup.md archive.md` | Przenosi plik lub zmienia jego nazwę. |
| rm | `rm archive.md` | Usuwa plik bez przenoszenia do kosza. |
| cat | `cat bash.md` | Wyświetla zawartość pliku. |
| clear | `clear` | Czyści ekran terminala bez usuwania historii. |

## Przykład użycia

```bash
mkdir test
cd test
touch plik.txt
ls -la
pwd
```
