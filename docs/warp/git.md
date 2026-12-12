
# WARP – Git Cheatsheet

## Podstawowe polecenia

| Polecenie | Przykład | Opis |
|---|---|---|
| git clone | `git clone URL` | Pobiera repozytorium. |
| git status | `git status` | Pokazuje stan repozytorium. |
| git add | `git add git.md` | Przygotowuje plik do commita. |
| git commit | `git commit -m "Update"` | Zapisuje zmiany. |
| git push | `git push -u origin feature/git-cheatsheet` | Wysyła zmiany i ustawia śledzenie zdalnej gałęzi. |
| git pull | `git pull --ff-only origin main` | Pobiera i dołącza aktualne zmiany bez dodatkowego merge commita. |
| git fetch | `git fetch origin` | Pobiera informacje o zdalnych zmianach bez zmiany plików roboczych. |
| git branch | `git branch` | Wyświetla lokalne gałęzie. |
| git switch | `git switch -c feature/test` | Tworzy branch i przełącza na niego. |
| git log | `git log --oneline -5` | Wyświetla pięć ostatnich commitów. |

## Przykład pracy z Git

```bash
git switch -c feature/test
git add .
git commit -m "Add files"
git push -u origin feature/test
```
