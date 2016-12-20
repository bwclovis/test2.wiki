## 4 How Do I / What's Going On?
NGBF pages are full of quirks, gotchas and other inconstancies. Here’s some we’ve found and ways around.

### 4.1 I NEED TO MAKE A CHANGE TO AN ALREADY CREATED STYLE SHEET, HOW DO I?

1.	First find the stylesheet, this can be a little bit of a pain since it SHOULD be referenced by GUID. Best bet is to inspect element and find the stylesheet that way in the styles tab.
2.	Once you find the stylesheet in Media library, click on edit, download, and save.
3.	Do whatever work needs to be done and back in Sitecore click detach, and then attach your new one.
4.	Once the Stylesheet icon appears again in the media window, under edit select submit.
5.	After it has been submitted, select the drop down arrow under edit and select approve.


**WARNING** – Changes to stylesheets have no work flow and do not need to be published. This means if you edit a stylesheet and reattach it, once you submit and approve they are LIVE.

### 4.2 I HAD TO MAKE A CHANGE TO A JAVASCRIPT FILE BUT THE CHANGE ISN’T SHOWING, WHAT’S GOING ON.
Javascript files currently are not versioned, so this usually shouldn’t be an issue, but if it is:

1.	Click on Edit.	
2.	On the right hand side of the Content tab, you will see a little number with a dropdown arrow, click on it.
3.	Click on Add Version.
4.	Under Edit, select check in.
5.	To verify, open your page in a browser and check the script, you should see an update under v=.

### 4.3 I NEED TO ADD A BACKGROUND IMAGE TO MY CSS, HOW DO I 
You will want to make the background url follow this format: /~/Media/%GUID-OF-IMAGE%.ashx

### 4.4	THERE’S THIS HUGE WHITESPACE AT THE BOTTOM OF THE PAGE, WHAT’S GOING ON
If you’re creating a page from scratch you’ll probably see this. Most of the time the issue is with CluDiv,overlay-localize,and overlay-login, which are at the bottom of the page. Adding a style to hide that is usually best bet. There could be other overlays causing this as well, but they are all located there.

### 4.5	I NEED TO EDIT A COMPONENT ON AN ALREADY CREATED PAGE, BUT THERE’S NO MARKUP, ONLY A FILE REFERENCE, WHAT’S GOING ON
This falls into what's known as a shared component, even though its not. All these can be found under Content > Modules> HTML Content, and then the path will point you the rest of the way.

### 4.6	I ADDED A NEW COMPONENT IN PRESENTATION DETAILS TO A PAGE AND IT LOOKS GOOD IN PREVIEW, BUT IN PRODUCTION ANOTHER OLDER COMPONENT IS THERE DUPLICATED, WHAT’S GOING ON?
Presentation details ( pre Sitecore 8) have a couple of pitfalls. First any edits on on currently in production will go live without a publish. This means if you remove one, it will be removed in production. If you add a new one, Sitecore will see a presentation detail has been added, but since its new and has never been published, it will just add a duplicate of the one above it. Best bet is to create these on a test page and add them when the page is ready to go live. 

### 4.7	I NEED TO UPDATE AN EXISTING PAGE BUT CAN’T SEEM TO LOCATE IT, HOW DO I?
There are several ways of locating a page in Sitecore. First you could use the search functionality,but the results can be mixed at best. The best way to locate a page is to go to System > Aliases and look for the page there ( it will have the same name as the URL of the page itself). Once there you can find the path to the page under 'Linked item".

### 4.8	I FOUND MY ISSUE, BUT IT’S IN A GLOBAL (BATCH) STYLESHEET AND IT NEEDS TO BE FIXED, HOW DO I?
This will have to be handled at the page level. Inside the stylesheet block, create a style tag and add it in there. Batch can only be done by a backend team. 