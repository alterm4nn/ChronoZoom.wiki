## Introduction ##

This guide covers everything you need know to install the ChronoZoom development environment tools, use GitHub to get ChronoZoom source code, and deploy ChronoZoom to an Azure hosted website.

If you are new to GitHub, we recommend reading [Learning to use GitHub for ChronoZoom development](/../LearningTouseGithub.md/) for more information on setting up your source code repository.

----------

## Contents ##

- [Overview and Technology](#overview-and-technology)
- [Tools and Requirements](#tools-and-requirements)
- [Get the ChronoZoom Source Code](#get-the-chronozoom-source-code)
- [Workflow Overview](#workflow-overview)
- [Create Databases for Testing and Development](#create-databases-for-testing-and-development)
- [How to document code](#how-to-document-code)

----------

## Overview and Technology ##

ChronoZoom is a zoomable interactive timeline for all of history,
which you can see at [www.chronozoom.com](http://www.chronozoom.com/).

Spending a few minutes on the [Introductory Tour](http://www.chronozoom.com/#@auto-tour=cd44d92d-8af3-4c4e-ab28-bf9a9397ea27) can give a great
overview of why ChronoZoom's zoomable timeline can powerfully
represent the vast expanse of time, and how humanity and recorded
history is such an infinitesimally small part of the chronological clock.

Explore all of the past - from the Big Bang, to the dinosaurs, to ancient
and modern history, or use ChronoZoom to create and share your own
historical collections and content.

The site is open source and built on a Microsoft technology stack utilizing
HTML5, with the interactive timelines using HTML5's canvas, LESS and CSS3,
plus over 20,000 lines of custom object-orientated JavaScript using jQuery,
as a rich single page JavaScript application (SPA) on the web client side.

The server side is written in C# and runs under .NET 4.0 with a thin ASP.NET
MVC page framework, a RESTful JSON API using WCF, a data entity layer, and a
back-end Microsoft SQL Server database. As such, the site is designed to run
on a Microsoft web server (IIS or Azure) and utilizes an Azure Access Control
Service to manage log-ins from Microsoft, Google or Yahoo accounts.

<sub>[return to contents](#contents)</sub>

----------

##  Tools and Requirements ##

### Required ###
- [Visual Studio 2012 or 2013](http://www.microsoft.com/visualstudio/eng/products/visual-studio-overview) or [Visual Studio Express for Web](http://www.microsoft.com/visualstudio/eng/products/visual-studio-express-for-web)
- If you are using Visual Studio 2012:
    - [Visual Studio 2012 Update 4](http://www.microsoft.com/en-us/download/details.aspx?id=39305)
    - [Web Essentials 2012](http://visualstudiogallery.msdn.microsoft.com/07d54d12-7133-4e15-becb-6f451ea3bea6). **Notes:** This now requires ASP.NET and Web Tools 2012.2. If you save a LESS file that's imported in the main cz.less, you also need to make a fake edit to cs.less and save that (just add and remove a space). This version of Web Essentials doesn't seem to chain recompilation of the parent when child import files are changed.
- [.NET 4](http://www.microsoft.com/en-us/download/details.aspx?id=17851) or [.NET 4.5](http://www.microsoft.com/en-us/download/details.aspx?id=30653)
    If you've installed .NET v4 rather than .NET v4.5 you may also need to
    make sure you've installed [Windows Identity Foundation](http://www.microsoft.com/en-us/download/details.aspx?id=17331) too.
- [Azure SDK for .NET](http://www.windowsazure.com/en-us/develop/downloads/)

### Recommended ###
- [Posh Git](https://github.com/dahlbyk/posh-git) Set up PowerShell with a customizable Git prompt!
- [Visual Studio Tools for Git](http://visualstudiogallery.msdn.microsoft.com/abafc7d6-dcaa-40f4-8a5e-d6724bdb980c) or [Git for Windows](http://code.google.com/p/msysgit/downloads/list?q=full+installer+official+git) (be sure to select 'Run Git from the Windows Command Prompt' during installation).
- [Chutzpah Test Adapter for Visual Studio 2012](http://visualstudiogallery.msdn.microsoft.com/f8741f04-bae4-4900-81c7-7c9bfb9ed1fe)
- Windows Identity Foundation (Install via: Control Panel, Programs and Features, Turn Windows Feature on or off, Turn on Windows Identity Foundation 3.5)
- [Stylecop](http://stylecop.codeplex.com/)
- [Beyond Compare](http://www.scootersoftware.com/moreinfo.php)
 - [Using Beyond Compare with Git](http://www.scootersoftware.com/support.php?zz=kb_vcs)
- [MarkdownPad for Windows](http://markdownpad.com/)
- [Jetbrains Resharper](http://www.jetbrains.com/resharper)
 - [Free license for open source development](http://www.jetbrains.com/eforms/openSourceRequest.action?licenseRequest=RSOSL)

### Optional ###
- [Web Platform Installer](http://www.microsoft.com/web/downloads/platform.aspx)
    - Note: This is not supported on Visual Studio Express for Web. It is only supported on Visual Studio 2012 Ultimate.
- [SQL Server Express 2012 SP1 with Tools (SQLEXPRWT)](http://www.microsoft.com/en-us/download/details.aspx?id=35579)
    - Use Mixed Mode Authentication, Azure doesn't support Integrated Mode security
- [Internet Information Server](http://www.iis.net/)

<sub>[return to contents](#contents)</sub>

----------

### Configure Web Essentials ###

Follow these steps to set the appropriate options for Web Essentials.

1. In Visual Studio, click **Tools**, then **Options**.
1. In the **Options** dialog, expand the **Web Essentials** node.
1. Click the **LESS** item and set **Compile files on save** to **True**.
1. Click the **JavaScript** item and set the following options to **True**:
    - **Create source map files**
    - **Minify files on save**

<sub>[return to contents](#contents)</sub>

----------

## Get the ChronoZoom Source Code ##
This section walks through the recommended steps for

1. If you have not already done so, install [Git for Windows](http://code.google.com/p/msysgit/downloads/list?q=full+installer+official+git) and sign up for [GitHub](http://github.com).
1. The master branch is here: [https://github.com/alterm4nn/ChronoZoom](https://github.com/alterm4nn/ChronoZoom).
1. Fork the repo by clicking **Fork**. For more information see [Fork a Repo](https://help.github.com/articles/fork-a-repo).

1. Clone the fork to your local computer by running the following command:

    ```
    git clone https://github.com/[your-GitHub-ID]/ChronoZoom.git
    ```

    You now have your own fork of the ChronoZoom project.

1. Navigate to the newly cloned directory.

    ```
    cd ChronoZoom
    ```

1. Add a new remote for the master repository (alterm4nn) (in this guide our is called "blessed").

    ```
    git remote add blessed https://github.com/alterm4nn/ChronoZoom.git

    ```
1. To view your remotes and their associated URLs, use the git [remote](http://git-scm.com/docs/git-remote) command:
    ```
    git remote -v
    ```

<sub>[return to contents](#contents)</sub>

----------

## Workflow Overview ##
This section describes a recommended workflow for working on features and bug fixes.

### Get the Latest Version ###
1. First, get the latest version of the code from the upstream repository ('blessed'). It is a good habit to do this on a regular basis.

    ```
    git checkout master
    git pull blessed master
    ```

### Create a Topic Branch ###
1. For each feature or bug fix you are working on, create a [topic branch](http://learn.github.com/p/branching.html) (also known as a feature branch). Topic branches are typically lightweight branches that you create locally and that have a name that is meaningful for you. Make all of your changes in the topic branch, and consider the master branch to be an "untouched" master that can be updated to get the latest changes with `git pull`.

1. Use the git [checkout](http://git-scm.com/docs/git-checkout) command to create, and then switch to, a topic branch:

    ```
    git branch branch_name
    git checkout branch_name
    ```

### Save your Changes ###
1. Save a set of changes locally by using the git [commit](http://git-scm.com/docs/git-commit) command. If you have added any new files, you'll need to add those first using the git [add](http://git-scm.com/docs/git-add) command.

    ```
    git commit -a -m "A description of the code changes I have just made."
    ```

1. Save your changes to your git remote by using the git [Push](http://git-scm.com/docs/git-push) command.

    ```
    git push origin branch_name
    ```
    This will create a new branch named 'branch_name' on your git remote, and copy all of your changes to that branch.

### Make a Pull Request ###

1. Switch to your master branch and get the latest version.

    ```
    git checkout master
    git pull blessed master
    ```
1. Change back to your topic branch and merge with the master branch.

    ```
    git checkout branch_name
    git merge master
    ```
1. Resolve any conflicts that arise.
1. <span style="color:red; font-weight:bold">Build the project!</span> This is important, since the build process compiles the various individual JavaScript files into one large file which is used in production. This composite file MUST be part of the check-in.
1. Push your changes to your repo.

    ```
    git push origin branch_name
    ```
1. Go to your GitHub repository and [create a pull request](https://help.github.com/articles/using-pull-requests/). This will alert Alterm4nn or other ChronoZoom project gatekeepers that you have made changes which must be reviewed.

    **IMPORTANT:** Any further checkins you make to the branch will automatically be included as an update to your pull request. If you have more work to check in that should not be included in the pull request, create a new topic branch to work in, and submit a new pull request later. If the pull request is not accepted and you need to make some minor changes, you can submit those on the original branch to update the pull request.

### Best Practices ###

- Always build the project before pushing your changes.
- If you add a new JavaScript file, update `\Source\Chronozoom.UI\Merge.cmd` to include the new file. This file is used by the build process to combine all JavaScript source files at build time.
- Do not make changes to the master branch. Instead, [create a topic branch](#create-a-topic-branch) for each feature or bug fix you are working on.
- Always merge your topic branch with the master branch BEFORE submitting a pull request. If you get a change conflict warning then the following may help:
    - http://softwarecave.org/2014/03/03/git-how-to-resolve-merge-conflicts/
    - https://help.github.com/articles/resolving-a-merge-conflict-from-the-command-line/
- If you have made a lot of commits, consider [rebasing](http://git-scm.com/book/en/v2/Git-Branching-Rebasing) to squash a long list of commits into a single commit. This will make it easier for code reviewers to review your code.
- If you've made a lot of changes and are still unfinished, you might want to check in each time you've finished a sub-task of your work, both as a back-up, and so you can more easily delineate each logical part in a different check-in note. This can also be useful if you use multiple workstations, or want to give someone else access to look at, pull or test a work in progress.

### Helpful Git Resources ###

If you're new to Git, there is a bit of a learning curve. Here are some helpful links:
* [Git Cheat Sheet](https://docs.google.com/viewer?url=https%3A%2F%2Fgithub.com%2Fgithub%2Ftraining-materials%2Fblob%2Fmaster%2Fdownloads%2Fgithub-git-cheat-sheet.pdf%3Fraw%3Dtrue) (Recommended)
* [Ensuring Upstream is Set Up](http://blogs.atlassian.com/2013/07/git-upstreams-forks/)
* [GitHub Boot Camp](https://help.github.com/categories/bootcamp/)
* [Online Pro Git Book](http://git-scm.com/book/en/v2)
* [Git Command Reference](http://gitref.org/)
* [Git Command Line Sandbox/Practice](https://try.github.io/)


<sub>[return to contents](#contents)</sub>

----------

## Create Databases for Testing and Development ##

ChronoZoom requires Microsoft SQL Server (2012 or 2014), which can be installed on a server or workstation, or hosted on Azure. Developers should create a local database for daily development, and an Azure database for testing.  The local database offers better performance, and it is easier to use from SQL Server Management Studio. An Azure database is required for testing, since ChronoZoom uses an Azure database in its production environment. Testing with an Azure database is critical, since it is possible for code that runs perfectly with a local database to fail with an Azure database. Some key differences include the following:

- You need to use the full `WITH (NOLOCK)` locking hint syntax, rather than just `(NOLOCK)`.
- You cannot specify a partition in your scripts (this makes sense for a cloud-based solution).
- Most stored procedures that are built in to other editions aren't available on the Azure platform.

Read more about [Azure SQL Guidelines and Limitations](https://msdn.microsoft.com/en-us/library/ee336245.aspx).

### Install SQL Server on a Workstation ###

ChronoZoom can be run with the following SQL versions:
- [SQL Server 2014 Express](http://www.microsoft.com/en-us/download/details.aspx?id=42299)
- [SQL Server Developer Edition](http://www.microsoftstore.com/store/msusa/en_US/pdp/SQL-Server-2014-Developer-Edition/productID.298540400)
- [SQL Server Standard Edition](http://www.microsoft.com/en-us/server-cloud/products/sql-server-editions/sql-server-standard.aspx)
- [SQL Server Enterprise Edition](http://www.microsoft.com/en-us/server-cloud/products/sql-server-editions/sql-server-enterprise.aspx)

You can also use [SQL Server Express LocalDB](https://msdn.microsoft.com/en-us/library/hh510202.aspx), which lets you use a specified file as the database, but does not provide the management tools. SQL Server Compact Edition (CE) has been deprecated in the ChronoZoom project due to the large number of syntax differences between this edition and others.

### Install SQL Server on Azure ###

There are no special requirements for ChronoZoom, so choose whichever options are appropriate for your circumstances (for example, hosting in a geographic region close to where you or your users reside).

### Create and Populate a New ChronoZoom Database ###

1. Add a connection string called "Storage" in web.config, and point it to the newly created database. The following example connection string will create a new database called "ChronoZoom" for a named instance called "MyInstance":

    ```
    <add name="Storage" connectionString="Data Source=.\MyInstance;Initial Catalog=ChronoZoom;Trusted_Connection=True" providerName="System.Data.SqlClient" />
    ```
    Point to 127.0.0.1 if you are not using a named instance:
    ```
    <add name="Storage" connectionString="Data Source=127.0.0.1;Initial Catalog=ChronoZoom;Trusted_Connection=True" providerName="System.Data.SqlClient" />
    ```

    For more details about connecting to a SQL database, refer to the example connection strings in web.config, or consult [connectionstrings.com](http://www.connectionstrings.com/sql-server).
1. When the ChronoZoom website is started and it connects to the database for the first time, it will detect that no schema exists. It will then create a new schema and populate the database with content including ChronoZoom's Cosmos ("Big History") collection from December 2014.

**Notes:**
- You can use the following SQL query to get the physical location of all SQL database files (and log files) on your local computer:
`SELECT name, physical_name AS current_file_location FROM sys.master_files`
- If you are running an Azure website, you can omit the connection string from web.config, and instead place the value in Azure's website configuration panel. This is a more secure option since your connection string does not need to be checked-in.

### Reset a ChronoZoom Database ###

If you need to "reset" your database later, to zap all of its contents, you can either delete and then create a new empty database, (recommended except on Azure,) and restart ChronoZoom, or you can run the following SQL script against your Azure db: *Chronozoom.Entities\SQL\UtilityScripts\DropTablesAzure.sql*.

### Customizing the Featured Content Tiles ###

Because the newly created database will only have one of the collections that appears in the Featured Content tiles, only the first two features content tiles  will work. You can edit your web.config to point to a different list of featured items if this is the case. This is only necessary if your instance of the database is for production use. See the `FeaturedContentListLocation` appKey setting, which points to a JSON file that provides a static list of featured items.

<sub>[return to contents](#contents)</sub>

----------



## How to Document Code ##
When making additions to ChronoZoom code it may be necessary to add or update triple-slash documentation comments. Documentation is currently generated for the following classes:

- Chronozoom.Entities
- Chronozoom.UI

If you make any changes to any members in either of these classes, you will need to:

1. Add new triple-slash comments or edit existing triple-slash comments according to your changes.
2. Run the [API doc conversion tool](https://github.com/alterm4nn/ChronoZoom/blob/master/Doc/tools/Using_API_Conversion_Tool.md).
