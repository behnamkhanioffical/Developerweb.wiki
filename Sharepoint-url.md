The below syntax will check whether this site can be renamed to TEST2 by checking if there is any other site with the same name.
Start-SPOSiteRename -Identity https://mydomain.sharepoint.com/sites/TEST1 -NewSiteUrl https://mydomain.sharepoint.com/sites/TEST2 -ValidationOnly

Below syntax will rename the site.
Start-SPOSiteRename -Identity https://mydomain.sharepoint.com/sites/TEST1 -NewSiteUrl https://mydomain.sharepoint.com/sites/TEST2