# FailSafe WeatherMonitor - Inlämningsuppgift 2 i kursen Databashantering SQL.

Konsolapp i C# som samlar in väderdata till en databas. 

## Funktioner

- Importera historisk data från `weather_data.csv` (felaktiga rader loggas i `bad_data.log`)
- Hämta live-data för Göteborg från Open-Meteo
- Visa väderstatistik per station (högsta, lägsta och medeltemperatur)

Byggd med .NET 11, EF Core 11 och Spectre.Console.

## Kom igång

1. Öppna `Weather monitor inlämning SQL.slnx` i Visual Studio 2026.
2. Välj startprofilen **LocalDB (Development)** och tryck F5.

Databasen skapas automatiskt vid start mot `(localdb)\MSSQLLocalDB`.

## Azure SQL

Anslutningssträngen till Azure ligger i `appsettings.Production.json`. Välj startprofilen **Azure (Production)** för att köra mot molnet.

Tabellerna migrerade till Azure med EF Core:

<img src="docs/azure-tables.png" alt="Tabellerna i Azure SQL" width="450">

## Säkerhet

Anslutningssträngarna är incheckade enligt uppgiftens instruktion. I ett riktigt projekt hade de legat i User Secrets och Azure Key Vault.