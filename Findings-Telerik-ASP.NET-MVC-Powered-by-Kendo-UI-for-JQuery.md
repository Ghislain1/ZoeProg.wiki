## Kendo UI for JQuery(Client-Side)
* [Hosting Kendo UI in Your Project](https://docs.telerik.com/kendo-ui/intro/installation/getting-started#hosting-kendo-ui-in-your-project)
    * Download the Bundles
    * Add the CSS and JavaScript references.
        * copy them(js,styles) to your web application root directory.
        * Include the Kendo UI JavaScript and CSS files in the head tag of your HTML document.
        + Initialize a Widget.--> controls here is called Widget e.g. DataPick Widget

* [Installing KendoUI on Your PC](https://www.telerik.com/account/product-download?product=KENDOUICOMPLETE)
    * Demo is inkl.
    * Path = C:\Program Files (x86)\Progress\Kendo UI for jQuery R3 2017 Contains
         * js Folder 
         * sytle Folder
         * typescript folder
    * Bundles= Container of  above folder 
* Add CSS and JavaScript References

* [Configuration of Kendo Ui for Asp.Net Core VS2017](https://docs.telerik.com/aspnet-core/getting-started/getting-started)
    * Create ASP.NET Core Project
    * Add NuGet Packages  conditions: [Telerik NuGet Private Feed](https://docs.telerik.com/aspnet-mvc/getting-started/nuget-install#set-up-nuget-package-source)
    * Install NuGet Packages
    * Add Telerik.UI.for.AspNet.Core package --> look  project.json (for VS2015) or csproj (for VS2017)  if is there
    * Registry 2 ways in  ConfigureServices ();
    * Registry the middleware  app.UseKendo(env);
    * Import the Kendo.Mvc.UI namespace in ~/Views/_ViewImports.cshtml through @using Kendo.Mvc.UI.
    * Copy the Kendo UI client-side resources ( 2 approaches)
        * Manual installation
        * Bower package installation
    * Register the Kendo UI styles and scripts in ~/Views/Shared/_Layout.cshtml.
    * Use a Kendo UI widget 




* [Installing Bower Packages for JQuery](https://docs.telerik.com/kendo-ui/intro/installation/bower-install)
    * [Bower](https://de.wikipedia.org/wiki/Laubengang)
    * Bower is a Neuget Package tool cmd for client-side app
    * Bower is container of framework like kendo.ui
    * required git ,bower and Node.js should be installed.
    * Bower is a popular package manager for the web that handles frameworks, libraries, assets, and utilities.
    * [Node.js ?](https://nodejs.org/en/)
    
    
* Kendo UI Controls
    * [TABSTRIP](http://demos.telerik.com/kendo-ui/tabstrip/sortable-closable)

## Telerik UI for ASP.NET MVC(server-side) [doc](https://docs.telerik.com/aspnet-mvc/introduction)
* Download & Installation
    + Contents after installation (js, styles, scr, wrapers-Folder)
    + MVC5 ---> R3 2017 SP2 has been installed
    + location= C:\Program Files (x86)\Progress\UI for ASP.NET MVC<version>

* Running the Sample Application
   + Go to the installation directory of Telerik UI for ASP.NET MVC
   + Load any project
   + Press CTRL+F5 to build and run the application.
   + [Example of App](https://github.com/telerik/kendoui-northwind-dashboard)

* [Upgrade](https://docs.telerik.com/aspnet-mvc/introduction)
   + Automatic Upgrade
   + Manual Upgrade
   + Troubleshooting
