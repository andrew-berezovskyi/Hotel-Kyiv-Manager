# The Hotel Kyiv Management System

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

The Hotel Kyiv Management System is a Windows desktop application for demonstrating hotel operations. It combines guest and administrator workflows in a Windows Forms interface backed by a local SQLite database.

## Workflows

- **Guests** can register, sign in, browse rooms, manage bookings, and view their account and contact information.
- **Administrators** manage rooms, users, staff, bookings, and payment records. The dashboard includes reporting and system settings.
- **First launch** initializes the local database and opens administrator setup if the database has no administrator.

## Run on Windows

Install the .NET 8 SDK. If you use Visual Studio, install its .NET desktop development workload and open [HotelManagementSystem.csproj](hotel%20management%20system/HotelManagementSystem.csproj). From the repository root, the CLI equivalent is:

```powershell
dotnet restore "hotel management system/HotelManagementSystem.csproj"
dotnet run --project "hotel management system/HotelManagementSystem.csproj"
```

Use the desktop project directly. The root solution includes a reference to a separate website checkout and can report a missing project on another machine.

[appsettings.json](hotel%20management%20system/Resources/appsettings.json) selects the SQLite path and carries mail settings. Point it at a disposable local database for evaluation. Use your own SMTP configuration when testing mail features, and keep credentials out of Git.

## Architecture

| Area | Source |
| --- | --- |
| Application startup and guest and administrator forms | [hotel management system/](hotel%20management%20system/) |
| Booking, payment, room, user, staff, and reporting logic | [HotelManagementSystem.Services/](HotelManagementSystem.Services/) |
| SQLite initialization and queries | [HotelManagementSystem.Data/](HotelManagementSystem.Data/) |
| Domain models and shared helpers | [HotelManagementSystem.Models/](HotelManagementSystem.Models/) and [HotelManagementSystem.Helpers/](HotelManagementSystem.Helpers/) |
| Voice command module | [HotelManagementSystem.Voice/](HotelManagementSystem.Voice/) |

The desktop project targets `net8.0-windows` and uses Windows Forms, SQLite, and NuGet UI libraries including ReaLTaiizor. The repository also contains separate [mobile](HotelManagementSystem.Mobile/) and [control](HotelManagementSystem.Controls/) project folders. For a detailed module map, see the [application notes in Ukrainian](hotel%20management%20system/README.md).

## Verification and related projects

No automated test project is included. For a local build check, run `dotnet build "hotel management system/HotelManagementSystem.csproj"` on Windows. A basic smoke check is to launch against a disposable database and open administrator setup, the guest room list, and the booking screen with sample data.

- [The Hotel Kyiv showcase](https://github.com/andrew-berezovskyi/Hotel-Kyiv-Showcase) presents the hotel concept in ASP.NET Core MVC.
- [The Hotel Kyiv download website](https://github.com/andrew-berezovskyi/web-for-hotel-management-system-software) presents the concept and offers a Windows installer. The desktop application's workflows use their own local SQLite database.

## License

Andrew Berezovskyi's original application code and documentation are available under the [MIT License](LICENSE). Third-party libraries, templates, trademarks, fonts, and bundled media are outside this grant. In particular, the EPPlus and Bunifu packages keep their own terms. See [Third-party notices](THIRD_PARTY_NOTICES.md) before redistributing the application.
