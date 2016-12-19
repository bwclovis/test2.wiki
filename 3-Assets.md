## 3 Assets

All assets should be placed in the Media Library. Current folder structure is year>project name, and then name of assets (Images, Scripts, styles, etc.).

### 3.1 ADD A NEW STYLE/SCRIPT FILE:
1.	Create a folder under the year by right clicking > Insert > Media Folder, and name it for the project (in this case it is called Netflix).
2.	Under that, create a folder for each asset in the same fashion.
3.	To upload a style:
    * Click on your styles folder
    * Select Upload files (Advanced) – This will give styles the ability to be versioned.
    * Browse to where the file is located on your pc, make sure “Make Uploaded Media Items Versionable”, and upload.
    * From the home tab in Sitecore, select edit > Submit and then Edit > approve.
4.	To upload a script file, follow the above, only select Upload files (at this time script files are not versioned) and Submit.

**WARNING** Changes to stylesheets have no work flow and do not need to be published. This means if you edit a stylesheet and reattach it, once you submit and approve they are LIVE. For info on editing a stylesheet see “How do I / What’s going on”.

### 3.2	ADDING ASSETS TO THE PAGE:
_This is using a stylesheet as an example._

1.	Go to the stylesheet in Media Library you wish to add.
2.	At the top you will see Item ID (will look something like {}).
3.	Remove the curly brackets and dashes.
4.	Use the following format for the src (scripts), href(css) and url(images) - /~/Media/%GUID%.ashx
5.	Add the sources to the appropriate place on the page (either in the stylesheet field or scripts field depending).
6.	To reference images in css, see “How do I / What’s going on”.

Using the GUID will allow for easy swapping of images (and other assets) without having to redo the code. Ending it in .ashx will make the asset pull from the CDN.

