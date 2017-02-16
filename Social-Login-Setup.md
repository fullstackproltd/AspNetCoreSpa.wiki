In order to get social login working in this applicaiton, Follow these steps:

1) Uncomment appropriate social login in Server/Extensions/ApplicationBuilderExtensions.cs


        // // Facebook Auth
            // app.UseFacebookAuthentication(new FacebookOptions()
            // {
            //     AppId = Startup.Configuration["Authentication:Facebook:AppId"],
            //     AppSecret = Startup.Configuration["Authentication:Facebook:AppSecret"]
            // });
            // // Google Auth
            // app.UseGoogleAuthentication(new GoogleOptions()
            // {
            //     ClientId = Startup.Configuration["Authentication:Google:ClientId"],
            //     ClientSecret = Startup.Configuration["Authentication:Google:ClientSecret"]
            // });
            // // Twitter Auth
            // // https://apps.twitter.com/
            // app.UseTwitterAuthentication(new TwitterOptions()
            // {
            //     ConsumerKey = Startup.Configuration["Authentication:Twitter:ConsumerKey"],
            //     ConsumerSecret = Startup.Configuration["Authentication:Twitter:ConsumerSecret"]
            // });
            // // Microsoft Auth
            // // https://apps.dev.microsoft.com/?mkt=en-us#/appList
            // app.UseMicrosoftAccountAuthentication(new MicrosoftAccountOptions()
            // {
            //     ClientId = Startup.Configuration["Authentication:Microsoft:ClientId"],
            //     ClientSecret = Startup.Configuration["Authentication:Microsoft:ClientSecret"]
            // });

            // // Note: Below social providers are supported through this open source library:
            // // https://github.com/aspnet-contrib/AspNet.Security.OAuth.Providers

            // // Github Auth
            // // https://github.com/settings/developers
            // app.UseGitHubAuthentication(new GitHubAuthenticationOptions
            // {
            //     ClientId = Startup.Configuration["Authentication:Github:ClientId"],
            //     ClientSecret = Startup.Configuration["Authentication:Github:ClientSecret"]
            // });

            // app.UseLinkedInAuthentication(new LinkedInAuthenticationOptions
            // {
            //     ClientId = Startup.Configuration["Authentication:LinkedIn:ClientId"],
            //     ClientSecret = Startup.Configuration["Authentication:LinkedIn:ClientSecret"]
            // });


2) Enter secrets for each login provider which you want to use

The reason to comment these lines for this repo is because this website is deployed on Azure and if secrets are empty strings in appsettings.json (which they are at the moment) then demo site will throw exceptions. Secrets cannot be exposed for security reason. Therefore for each social login you need to setup an application on their developers website and add those secrets in appsettings.json file.

For more information on setting up application on third party login provider, follow this example:
https://docs.asp.net/en/latest/security/authentication/sociallogins.html