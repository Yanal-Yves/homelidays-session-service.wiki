# Add references

You should add references in your ASP.NET web application to:

1. `Homelidays.Web.SessionService.dll` whose location is in the Global Assembly Cache.  
    This is how the file was added at Homelidays (at that time NuGet did not exist yet):
    1.  Close your Visual Studio Solution
    2.  Open with a text editor (like Notepad++ the csproj where you want to add the SessionService.
    3.  Identify where the assemblies like System are referenced
    4.  Add <Reference Include="Homelidays.Web.SessionService" />
    5.  Save and close the file in the text editor
    6.  Open the solution in Visual Studio
2. `log4net.dll`
    The assembly could be found in the installation folder.  
    If you choose the default installation path and depending if you install x64 or x86 versions, you may found this folder either on:
    1.  C:\Program Files\Homelidays\Session Service x64 or
    2.  C:\Program Files\Homelidays\Session Service x86.

# Configure the Homelidays.Web.SessionService assembly

The assembly needs an appSettings whose key is `SessionServiceConfigDirectory` to set its configuration folder (i.e. the folder where the `AspSessionServiceConfigAdo.Net.xml` is located) so that it can get its connection string.  
This location is typically the installation folder but can be any folder where your application has read access.  
To do it simply add the following appSettings in the Web.Config of your web application.

``` XML
<appSettings> 
    <add key="SessionServiceConfigDirectory" value="C:\Program Files\Homelidays\Session Service x64"/> 
</appSettings>
```

/!\ **Update the path according to where you installed the Homelidays Session Service** /!\

# Option 1: Integrating the SessionService via code behind (ASP.NET Web Form only)

Any .aspx page should inherit the `Homelidays.Web.SessionService.SessionPage` class that inherit `System.Web.UI.Page`.

`Homelidays.Web.SessionService.SessionPage` exposes an `AspSession` member that allows you to access the ASP session.

Your code behind should looks like :

``` CSharp
using  Homelidays.Web.SessionService;

public partial class SessionService_Test : SessionPage 
{ 
   protected void Page_Load(object sender, EventArgs e) 
    { 
        this.AspSession["DotNetIntValue"] = 12; 
        foreach (var item in this.AspSession) 
        { 
            LContentSess.Text += "Key : " + item.Key + " Value : " + item.Value + "<br/>"; 
        }

        if (((int)this.AspSession["DotNetIntValue"]) == 12) 
        { 
            Response.Write("blabla"); 
        } 
    } 
}
```

In this example, the aspx page should contain a label:

``` XML
<asp:Label ID="LContentSess" runat="server" Text=""></asp:Label>
```

If the session is needed in an Handler (.ashx) you will need to take inspiration from the `Homelidays.Web.SessionService.SessionPage` to access the Homelidays Session Service your self (not a big deal).

# Option 2: Integrating the SessionService via a module (ASP.NET Web Form and ASP.NET MVC)

The principle is to instantiate the SessionService in the beginRequest event and to store the session to the database in EndRequest event.

Update the web.config to use the module

``` XML
<system.web>
   …
     <httpModules>
      …
        <!-- For IIS classic mode only -->
      <add name="SessionServiceModule" type="MvcApplication1.MyModule1" />
    </httpModules>
</system.web>

…

<system.webServer>

    …
       <!-- For IIS integrated mode only -->
    <modules>
      …
      <add name="SessionServiceModule" type="MvcApplication1.MyModule1" />
    </modules>
</system.webServer>
```

Create an abstract class ControllerBase that inherit the Controller class. All your controllers that need the session service will required to inherit from the ControllerBase class.

``` CSharp
namespace MvcApplication1.Controllers
{
    using System;
    using System.Web.Mvc;
 
    using Homelidays.Web.SessionService;
 
    /// <summary>
    /// The controller base.
    /// </summary>
    public abstract class ControllerBase : Controller
    {
        /// <summary>
        /// The session state : FOR SESSION SERVICE
        /// </summary>
        private AspSession aspSession;
 
        /// <summary>
        /// Gets the session state : FOR SESSION SERVICE
        /// </summary>
        public AspSession AspSession
        {
            get
            {
                if (this.aspSession == null)
                {
                    this.aspSession = System.Web.HttpContext.Current.Items["HomelidaysAspSession"] as AspSession;
                    if (this.aspSession == null)
                    {
                        throw new Exception("Please make sure that the MyModule1 is configured in web.confg");
                    }
                }
 
                return this.aspSession;
            }
        }
    }
}
```

Then in your controller you can access the SessionService object like this:

`this.AspSession["DotNetIntValue"] = 12;`

For ASP.NET WebForm:

``` CSharp
using  Homelidays.Web.SessionService;

/// <summary>
/// The session state : FOR SESSION SERVICE 
/// </summary>
private AspSession aspSession;

/// <summary>
/// Gets the session state : FOR SESSION SERVICE
/// </summary>
public AspSession AspSession
{
    get
  {
        if (this.aspSession == null)
    {
            this.aspSession = System.Web.HttpContext.Current.Items["HomelidaysAspSession"] as AspSession;
       if (this.aspSession == null)
       {
                  throw new Exception("Please make sure that the MyModule1 is configured in web.confg");
       }
        }

    return this.aspSession;
   }
}

public partial class SessionService_Test : SessionPage 
{
    protected void Page_Load(object sender, EventArgs e) 
    { 
        this.AspSession["DotNetIntValue"] = 12; 
        foreach (var item in this.AspSession) 
        { 
            LContentSess.Text += "Key : " + item.Key + " Value : " + item.Value + "<br/>"; 
        }

        if (((int)this.AspSession["DotNetIntValue"]) == 12) 
        { 
            Response.Write("blabla"); 
        } 
    } 
}
```