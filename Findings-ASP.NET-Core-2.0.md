# My Findings
## [Die Abhängigkeitsinjektion(Services)](https://docs.microsoft.com/de-de/aspnet/core/fundamentals/dependency-injection)
### Abhängigkeitsinjektion (Depenceny Injection)?
### Konstruktor-Injection-Verhalten
### Framework-Dienste verwenden
### Registrieren Ihre eigenen Dienste
#### Singleton-Lebensdauerdienste
#### Bereichsbezogene Lebensdauerdienste

## [Middleware==Middlewarepipeline](https://docs.microsoft.com/de-de/aspnet/core/fundamentals/middleware?tabs=aspnetcore2x)
### Wozu?
   + zum Verarbeiten von Anforderungen und Antworten
   + **Anforderung Delegaten** werden verwendet, um die Pipeline zu erstellen

### Erstellen eine middlewarepipeline mit IApplicationBuilder
   + In der Methode Configure()
   + Ausführen--> Run() 
   + Zuordnung --> Map, MapWhen()
   + Verwenden --> Use()
   + Middleware-Komponenten e.g. Ausnahme/Fehlerbehandlung, MVC

### Sortieren==Die Reihenfolge der  Middleware-Komponenten
   + Ausnahme/Fehlerbehandlung
   + Statische Dateiserver
   + Authentifizierung
   + MVC 

### Schreiben von middleware
   + Middleware-Delegat in einer Klasse und Erweiterungsmethode macht die Middleware über IApplicationBuilder
   + e.g. RequestCultureMiddleware  und RequestCultureMiddlewareExtensions
   +

### Abhängigkeiten pro Anforderung?


## [Statischen Dateien in ASP.NET Core](https://docs.microsoft.com/de-de/aspnet/core/fundamentals/static-files)
   + Bereitstellen statischer Dateien
      + In der Regel in Wwwroot" Ordner
      + Statische Dateien oder Ressourcen siind z.B. HTML, CSS, Bild und JavaScript ...
      + UseContentRoot(Directory.GetCurrentDirectory()) where?
      + e.g. Anforderung http://localhost:9189/images/banner3.jpg
      + app.UseStaticFiles() dient zur Konfiguration von Middleware um statische Resources zu bearbeiten--> in configure();

   + Eigene Folder für statischer Dateien bereitstellen 
       + Nicht in  Wwwroot" Ordner 
       + MyStaticFiles Odrner
       + app.UseStaticFiles(new StaticFileOptions()...)
       + Eine Anforderung zum http://<app>/StaticFiles/test.png dient der test.png Datei.
   
   + Header Reponse Format in HTML
       + Cache-Control Header ?
       + F12 Chrome

   + [Aktivieren die Verzeichnissuche](https://docs.microsoft.com/de-de/aspnet/core/fundamentals/static-files#enabling-directory-browsing)
       + Liste von Verzeichnissen und Dateien anzeigen
       + UseDirectoryBrowser () Methode über configure
       + AddDirectoryBrowser() ist die erforderlichen Dienste 

    + [Standarddokument bedient](https://docs.microsoft.com/de-de/aspnet/core/fundamentals/static-files#serving-a-default-document)
       + Mit UseDefaultFiles, Anforderungen an einen Ordner gesucht werden Index.htm oder  default.htm
       +  Man kann  Standardnamen  ändern über DefaultFilesOptions.
    
    + [UseFileServer](https://docs.microsoft.com/de-de/aspnet/core/fundamentals/static-files#usefileserver)
       + kombiniert die Funktionalität der UseStaticFiles, UseDefaultFiles, und UseDirectoryBrowser.
       + app.UseFileServer(enableDirectoryBrowsing: true);


    + 
##[Razor-Seiten](https://docs.microsoft.com/de-de/aspnet/core/tutorials/razor-pages/model)
* Projektdateien und -ordner
    * wwwroot
    * Startup.cs
* Hinzufügen eines Datenmodells

# ASP.NET Core MVC
   + Drei Hauptgruppen von Komponenten:(Modelle, Ansichten, Controller)
   + Das Muster erleichtert erzielen Trennung von Anliegen

## [Model Verantwortlichkeiten](https://docs.microsoft.com/de-de/aspnet/core/mvc/overview)
* Model Aufgabe( wozu dient ein Modell?)
    + stellt den Zustand der Anwendung
    + stellt Geschäftslogik (stellt die Struktur des Modells)
    + stellt  Vorgänge, die von ihm ausgeführt werden soll
    + Stark typisierte Ansichten nutzt man in der Regel von ViewModel-Typen
    +  [Arten von Modelltypen](http://deviq.com/kinds-of-models/) (5 type)
        + Domain Model
        + View Model
        + Binding Model
        + API Model
        + Persistence Model

## [View Verantwortlichkeiten](https://docs.microsoft.com/de-de/aspnet/core/mvc/overview)
* Welche Role haben die Ansichten ?
    + Darstellung von Inhalten über die Benutzeroberfläche zuständig
    + Verwenden sie die Razor-Ansichtsmodul .NET Code 
    + Verwenden sie die KendoUI Framework
    + [Ansichtskomponente](https://docs.microsoft.com/de-de/aspnet/core/mvc/views/view-components)  um die Sicht zu vereinfachen.
 
