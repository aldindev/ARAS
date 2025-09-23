<img width="1576" height="558" alt="image" src="https://github.com/user-attachments/assets/20cccce7-41aa-41cd-be28-f97d5ca7cf10" />

This page will absolutely not change your Azure AD password.

Why You Are Seeing This Page
This page is for setting a local password that would be stored only in your application's ARAS_DB database. Here’s the breakdown:

Local User Creation: When you logged in with your Azure AD account for the first time, the application correctly created a corresponding user profile for you in its own database. This local profile is used to manage your roles and claims within the application.

No Local Password: This local user was created without a password because you authenticated through Azure AD. The application doesn't know, nor does it need, your Azure AD password.

The "Change Password" Redirect: You likely navigated to this page by clicking the "Password" link in the "Manage your account" section. The "Change Password" page is designed for users who have an existing local password. Its logic first checks if your local account has a password set. Since it doesn't, it automatically redirects you to this "Set your password" page first.

In short, this page is part of the standard ASP.NET Core Identity workflow. It's offering you the option to add a separate, local password to your account so you could potentially log in directly to this application without going through Azure AD.

Recommendation
If you intend for all users to authenticate exclusively through Azure AD, you can safely ignore this page. Users do not need to set a local password.

To avoid confusion for your users, you can simply remove the "Password" link from the management menu.

File to Edit: Components/Account/Shared/ManageNavMenu.razor

```
@using Microsoft.AspNetCore.Identity
@using ARAS.Data

@inject SignInManager<ApplicationUser> SignInManager

<ul class="nav nav-pills flex-column">
    <li class="nav-item">
        <NavLink class="nav-link" href="Account/Manage" Match="NavLinkMatch.All">Profile</NavLink>
    </li>
    <li class="nav-item">
        <NavLink class="nav-link" href="Account/Manage/Email">Email</NavLink>
    </li>
    @* Remove or comment out the link below *@
    @*<li class="nav-item">
        <NavLink class="nav-link" href="Account/Manage/ChangePassword">Password</NavLink>
    </li>*@
    @if (hasExternalLogins)
    {
        <li class="nav-item">
            <NavLink class="nav-link" href="Account/Manage/ExternalLogins">External logins</NavLink>
        </li>
    }
    <li class="nav-item">
        <NavLink class="nav-link" href="Account/Manage/TwoFactorAuthentication">Two-factor authentication</NavLink>
    </li>
    <li class="nav-item">
        <NavLink class="nav-link" href="Account/Manage/PersonalData">Personal data</NavLink>
    </li>
</ul>

@code {
    private bool hasExternalLogins;
    protected override async Task OnInitializedAsync()
    {
        hasExternalLogins = (await SignInManager.GetExternalAuthenticationSchemesAsync()).Any();
    }
}
```
