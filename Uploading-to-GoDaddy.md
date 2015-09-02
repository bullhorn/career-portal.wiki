The second step in the deployment process is to upload the configured Bullhorn Career Portal release package to a website hosting service. The following guide walks through the process of uploading to a GoDaddy cPanel website:

***

**1. Create or sign into an GoDaddy Account**

Hosting the Bullhorn Career Portal on GoDaddy requires the use of the cPanel website. If you do not already have a GoDaddy account, **[create one here](http://www.godaddy.com)**.

***

**2. Create or navigate to a GoDaddy cPanel Website**

If you are currently hosting your website at GoDaddy, you can upload the Bullhorn Career Portal to that website. Log into your hosting account in a browser using credentials provided when you purchased and configured your website. If you do not have a GoDaddy website, you can create one by logging into your new GoDaddy account and selecting `Hosting -> Web Hosting` from the GoDaddy site menu:

![GoDaddy Site Hosting](media/GoDaddyHosting.png)

Navigate to your GoDaddy Account page and locate the website hosting plan where you will host the Bullhorn Career Portal (GoDaddy allows you to have multiple hosting plans under a single account) under the `Web Hosting` section:

![GoDaddy Account](media/GoDaddyAccount.png)

Click the `Manage` button. The cPanel Hosting page appears:

![GoDaddy Control Panel](media/GoDaddyControlPanel.png)

***

**3. Create a Directory to Host Bullhorn Career Portal Content**

In the cPanel Hosting page, click the `File Manager` button. A `File Manager Directory Selection` popup may appear. Select `Web Root` and click the `Go` button:

![GoDaddy Directory Selection](media/GoDaddyDirectorySelection.png)

The cPanel File Manager opens in a new browser tab. Click the `+ Folder` button to create a new directory. Enter `careerportal` or similar in the `New Folder Name` field and click the `Create New Folder` button:

![GoDaddy New Folder](media/GoDaddyNewFolder.png)

The newly created directory will will act as the root path to the Bullhorn Career Portal. For example, if your site is `www.example.com`, creating a directory `careerportal` would result in the Bullhorn Career Portal being hosted at `www.example.com/careerportal`.

***

**4. Upload Bullhorn Career Portal package to the Newly Created cPanel Directory**

Click the newly created directory in the list view of the cPanel File Manager. The contents of the directory will be empty. Click the `Upload` button. A File Upload popup appears:

![GoDaddy File Upload](media/GoDaddyFileUpload.png)

Click the `Browse...` button. Navigate to the location of your extracted and configured Bullhorn Career Portal package from the `Download and Configure` step, and select a file to upload. Repeat this process for each file and subfolder in the Bullhorn Career Portal package (each must be done seperately). When complete, the cPanel File Manager List View should look similar this:

![GoDaddy Contents](media/GoDaddyUploaded.png)

***

**5. Test your Bullhorn Career Portal**

Navigate to your website in a browser, paying careful attention to ensure that the Bullhorn Career Portal GoDaddy cPanel root directory is included in the URL; for example, `http://www.example.com/careerportal`. Verify the portal is displaying jobs published via the Bullhorn ATS/CRM JobCast screen.

***

**That's it!** Your configured Bullhorn Career Portal is uploaded and ready for use!



