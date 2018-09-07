1. Instance
1. Tenant
1. TenantId
1. Application Id (Client Id)
1. Scopes
1. Policies
1. 1. Authorization Policies
1. 2. Authentication Policies
1. 2. 1. SignUpSignInPolicyId
1. 2. 2. SignInPolicyId
1. 2. 3. SignUpPolicyId
1. 2. 4. ResetPasswordPolicyId
1. 2. 5. EditProfilePolicyId
1. CallbackPath
1. SignOutCallbackPath
1. ClientSecret
1. RedirectUri
1. ApiScopes


**Instance :**
Microsoft common login authority page as a base address for all clients and tenants

**Tenant :**
It is the domain name created for our tenant for replicating our On Premises Active Directory.

**TenantId :**
Unique Id for Tenant, can be used place of tenant within URL Segments

**ApplicationId :**
Unique Id generated at the time of registering app in Azure Ad Portal or V2 Portal.

**Scopes and Consent :**
Go through this [link](https://docs.microsoft.com/en-us/azure/active-directory/develop/v2-permissions-and-consent)

**Policies**
When authentication come into the picture we have Authentication policies and Authorization policies
1. Authentication Policy :
These are defined in Azure AD B2C Tenant Application Registration. Refer [this](https://docs.microsoft.com/en-us/azure/active-directory-b2c/active-directory-b2c-reference-policies) for more info.

2. Authorization Policies :
These policies are defined with in an API to manage permission and authorizations within an Action methods.
example :
* services.AddAuthorization(options =>
* {
*  options.AddPolicy("todolistadmin", policyAdmin =>
*  {
*    policyAdmin.RequireClaim("role", "todolist.admin");
*  });
*  options.AddPolicy("todolistuser", policyUser =>
*  {
*   policyUser.RequireClaim("role", "todolist.user");
*  });
*  options.AddPolicy("todolist", policyUser =>
*  {
*   policyUser.RequireClaim("scope", "todolist");
*  });
* });
These policies can be used with in actions within controller as follows
[Authorize("todolistuser")]
[HttpGet]
public IEnumerable<TodoItem> Get()
{........}

**CallbackPath :**
For Authorization Code flow the middleware will register this path to be the redirect url for the Authentication scheme specified.

