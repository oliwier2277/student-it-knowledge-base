
# PRG1 – .NET CLI Cheatsheet

## Podstawowe polecenia

| Polecenie | Przykład | Opis |
|---|---|---|
| dotnet --version | `dotnet --version` | Pokazuje wersję SDK. |
| dotnet --list-sdks | `dotnet --list-sdks` | Wyświetla zainstalowane wersje SDK. |
| dotnet new list | `dotnet new list` | Pokazuje dostępne szablony. |
| dotnet new console | `dotnet new console` | Tworzy aplikację konsolową. |
| dotnet new console -n | `dotnet new console -n MyApp` | Tworzy projekt o nazwie MyApp. |
| dotnet restore | `dotnet restore` | Pobiera zależności projektu. |
| dotnet build | `dotnet build` | Kompiluje projekt. |
| dotnet run | `dotnet run --project MyApp` | Uruchamia wskazany program. |
| dotnet clean | `dotnet clean` | Usuwa pliki powstałe podczas kompilacji. |

## Tworzenie aplikacji konsolowej

```bash
dotnet new console -n MyApp
cd MyApp
dotnet restore
dotnet build
dotnet run
```
