# Intro
- DotNet Command
- [Command](https://docs.microsoft.com/de-de/dotnet/core/tools/?tabs=netcore2x)
- Was ist CLI(command-line interface, CLI))?
- DotNet CLI exmaple ? dotnet run dotnet build, dotnet clean  in Projekebene.

- Erweiterungen des <b>CSPROJ-Formats </b> für .NET Core
- [CSPROJ-Formats ?](https://docs.microsoft.com/de-de/dotnet/core/tools/csproj)

- Web-Api

# Motivation

# Terminologie
   - Der **Client** ist das Medium, das die Web-API nutzt (mobile App, Browser und e.g PostmanAPI Dev)
   - Ein **Modell** ist ein Objekt, das die Daten in der App darstellt.
   - Ein **Controller** ist ein Objekt, das HTTP-Anforderungen verarbeitet und die HTTP-Antwort erstellt.

   - In-Memory Database?
   - [PostmanAPI](https://www.getpostman.com) ??
   - [Hello Web API](https://docs.microsoft.com/de-de/aspnet/core/tutorials/first-web-api)
   - CRUD-Vorgänge ??
  
# Erstellen einer SPA mit ASP.NET Web-API und Angular.js
   - [Intro](https://docs.microsoft.com/de-de/aspnet/web-api/overview/getting-started-with-aspnet-web-api/build-a-single-page-application-spa-with-aspnet-web-api-and-angularjs#overview)
   - [code](https://github.com/Microsoft-Web/WebCampTrainingKit/releases)
   - [SPA Vorlage](https://docs.microsoft.com/de-de/aspnet/core/spa/angular?tabs=visual-studio) using Angular
      - Fügen Sie Seiten, Bilder, Stile, Module, usw. an.
      - Führen Sie Befehle ng
      - Installieren Sie Npm-Pakete
      - Veröffentlichen und Bereitstellen
      - Unabhängig ausgeführt "Ng Serve"  und <b> dotnet new angular </b>
      - Serverseitiges rendering(<b> SSR </b>)

# Erstellen einer Web-API
   - Diagramm für den Grundentwurf einer App.
   - Erforderliche Komponenten (Welche Komponente braucht man um WEB-API zu erstellen)
   - Projekt erstellen mit VS2017
   - Hinzufügen einer Modellklasse( e.g. TodoItem)
   - Erstellen des Datenbankkontexts (e.g TodoContext )
   - [DataContext registrieren](https://docs.microsoft.com/de-de/aspnet/core/tutorials/first-web-api#register-the-database-context)
   - CRUD-Vorgänge in Postman??