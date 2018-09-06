Welcome to the Implement-Azure-AD-and-Azure-AD-B2C-V2-OpenIdConnect-AspNetCore-WebApp-WebAPI-using-MSAL wiki!

Project implementing Web App and Web API with Azure AD and Azure AD B2C V2 using MSAL with OpenIdConnect protocol. Dual Authentication and Authorization

Azure AD App Registration for V2 needs to be done on 'https://apps.dev.microsoft.com/'.
and
For Azure AD B2C App Registrations on Azure AD portal, Search for 'Azure AD B2C' for registering Azure AD application.

Azure AD V1 applications and V2 apps are designed to be run in entirely different manner.

For Apps Registered in Azure AD apps we cannot define scopes for our Web API, Now in V2 it adds an aditional feature to add a platform for the application Registered.

Currently Azure AD V2 supports 3 kinds of applications

1. Web App
2. Web API
3. Native Client (Mobile Apps)

Coming to B2C, we have all these features ready and can be used within the azure portal itself.

**Teminology :**