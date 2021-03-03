After provisioning your bot resources for your Calendar Skill, follow these steps to set up the correct authentication and permissions for Microsoft Graph:

1. Configure scopes on the Microsoft App Registration
   1. Open your Bot Channels Registration resource in the Azure Portal and go to the Configuration tab   
   1. Click **Manage** beside the Microsoft App ID field to navigate to your Microsoft App Registration settings
   1. Select API permissions
   1. Click Add a permission and select **Microsoft Graph > Delegated permissions**
   1. Add the following scopes:
      - Calendars.ReadWrite
      - Contacts.Read
      - People.Read
      - User.ReadBasic.All
   1. Click **Add permissions**

2. Add an OAuth Connection to your bot
     1. Open your Bot Channels Registration resource in the Azure Portal and go to the Configuration tab
     1. Click **Add OAuth Connection Settings**
     1. Give your connection a name (save this for a later step)
     1. Select **Azure Active Directory v2** as the service provider
     1. Fill in the following information
          - Client id: your Microsoft App ID
          - Client secret: your Microsoft App Password
          - Tenant ID: common
          - Scopes: Calendars.ReadWrite Contacts.Read People.Read User.ReadBasic.All 

3. In your bot appsettings in Composer, set the oauthConnectionName property to the connection name you set in step 2iii

4. Now you can log into the Calendar Skill using one of the accounts from [this list](https://fuselabs.visualstudio.com/Solutions/_wiki/wikis/Solutions.wiki/61/Azure-AD-users)
     1. To access the passwords for the accounts, click the Azure Key Vault link then copy the secret value
     
