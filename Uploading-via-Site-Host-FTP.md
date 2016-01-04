The second step in the deployment process is to upload the configured Bullhorn Career Portal release package to a website hosting service. FTP (File Transfer Protocol) is a popular way to upload files to a hosting account. The following guide walks through the process of uploading the Bullhorn Career Portal package to a website host via FTP:

[![Gerneral File Upload via Site Host FTP](media/GeneralFileUploadSiteHostFTP.png)](https://www.youtube.com/watch?v=ox5Kbqgm0io)

***

**1. Acquire FTP Credentials from your Website Host**

A vast majority of website hosts support uploading site content via FTP. You will need FTP login information from your website host. The location of this information is dependent on your specific provider, but most display the information in your site account management area. Log into your hosting account and search for "FTP Details" or similar in the provider's search function or support documentation. You will need an `FTP Hostname`, `FTP Username` and `FTP Password`, and optionally an `FTP Port`.

***

**2. Download and Install an FTP Client**

An FTP Client is software designed to transfer files back and forth between two computers over the internet. It needs to be installed on your computer and can only be used with a live connection to the internet. With an FTP client file transfers are made by simply dragging and dropping files from one pane to the other.

**[FileZilla](https://filezilla-project.org)** is a popular and free FTP client. Download, install and launch **[FileZilla](https://filezilla-project.org)** or your preferred FTP client.

***

**3. Connect to your Website Host**

In your FTP client, choose `New Connection` or a similar command from the application menu or list of command buttons. In **FileZilla**, you can open a new connection using the `Quickconnect` command button directly on the FTP interface. Provide the `FTP Hostname`, `FTP Username` and `FTP Password` when connecting. Provide the `FTP Port` or a default value of `21` if prompted, and click the `Connect` button or similar:

![Connect with FileZilla](media/FileZillaConnect.png)

***

**4. Create a Directory to Host Bullhorn Career Portal Content**

Typically a website host locates all site content in a `www`, `wwwroot`, `htmlroot` or similar folder; refer to your provider for specific details. Using your FTP Client, open the site content directory of the remote site and create a directory named `careerportal` or similar:

![Create an FTP Directory](media/FileZillaDirectory.png)

The directory will will act as the root path to the Bullhorn Career Portal. For example, if your site is `www.example.com`, creating a directory `careerportal` would result in the Bullhorn Career Portal being hosted at `www.example.com/careerportal`.

***

**5. Upload Bullhorn Career Portal package to the FTP Directory**

Navigate to the newly created directory in the `Remote Site` or similar panel in your FTP client. Navigate to the location of your extracted and configured Bullhorn Career Portal package from the `Download and Configure` step in the `Local Site` or similar panel in your FTP client. Drag and drop each directory and file from the `Local Site` or similar panel to the `Remote Site` or similar panel in your FTP client.

When the transfer is complete, your remote directory should appear identical to your local directory:

![FTP Transfer](media/FileZillaTransfer.png)

***

**6. Test your Bullhorn Career Portal**

Navigate to your website in a browser, paying careful attention to ensure that the Bullhorn Career Portal FTP root directory is included in the URL; for example,`http://www.example.com/careerportal`. Verify the portal is displaying jobs published via the Bullhorn ATS/CRM JobCast screen.

***

**That's it!** Your configured Bullhorn Career Portal is uploaded and ready for use!



