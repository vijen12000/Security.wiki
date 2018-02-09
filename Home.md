Adding Microsoft Identity to a project with no authentication from Scratch
1. Create WebApp with no authentication
2. Add Microsoft.aspnet.identity.owin package
3. add Microsoft.aspnet.identity.EntityFramework package
4. Install Microsoft.owin.host.systemweb
5. Install microsoft.owin.security.cookies
6. Install-Package Microsoft.Owin.Security -Version 2.1.0
7. Right Click and add owinstartup file
8. configure owin with following commands
 const string connectionString= "Data Source=.\SQLEXPRESS;Initial Catalog=Identity.1.0;User Id=sa;Password=Password@1";
            app.CreatePerOwinContext(() => new IdentityDbContext(connectionString));
            app.CreatePerOwinContext<UserStore<IdentityUser>>((opt, cont) => new UserStore<IdentityUser>(cont.Get<IdentityDbContext>(connectionString)));
            app.CreatePerOwinContext<UserManager<IdentityUser>>((opt, cont) => new UserManager<IdentityUser>(cont.Get<UserStore<IdentityUser>>(connectionString)));
 app.CreatePerOwinContext<SignInManager<IdentityUser, string>>((opt, cont) => new SignInManager<IdentityUser, string>(cont.Get<UserManager<IdentityUser>>(), cont.Authentication));

            app.UseCookieAuthentication(new CookieAuthenticationOptions
            {
                AuthenticationType = DefaultAuthenticationTypes.ApplicationCookie
            });

9. To Add External Login add package Microsoft.Owin.Security.Google
10.