# Welcome to the Fed CM Wiki

## 1 THE BASICS:

This will not cover all aspects of pages in NGBF, but only how they pertain with work in FED-CM. I’ll use the Netflix page as an example ().

###  1.1 CONTENT WINDOW: 
 
the area you will find yourself in most is “Page Information”. Here there are areas for:
* Page Title – Self-explanatory.
* Content Heading – Rarely, if ever used.
* Show XPBar – Always left checked.
* Spanish Page URL – Link to translate page, usually follows prepending the normal url with ‘es’.
* Stylesheets- This is the place to Link your stylesheets and include styles. For more info go to [[adding assets to the page| adding assets]] section.
* Scripts – Place to link script files and page scripts. For more info go to [[adding assets to the page| adding assets]] section.
* Mobile URL – Used for pages that have separate mobile pages.

### 1.2 TOOL BAR:

* Home
    * Edit – Set page to edit and send changes to preview.
* Navigate
    * Subitems – Lets you see what items are under the page and go to them quickly.
    * Favorites – Save links to pages/components you’re working on.
    * Search – A way to look around in Sitecore to find components/pages. For other ways, go to “How Do I”.
* Review	
    * My Items – Shows you what pages you have opened / locked and lets you unlock one or all.
* Presentation
    * Details – Shows you what current components are on a page, their data source, and allows you to rearrange then and add new ones. For more details see adding components to a page.
    * Aliases – Create the URL you will be using for the page and remove old ones.

## 2 Page Creation
New NGBF pages have a lot of moving parts. To simplify things, a simple FED template was created here:
This includes the face lifted navigation, footer and mobile nav with polyfill for accessibility. You can start by comping this or, finding a page similar to the project and copying that.

### 2.1 GETTING STARTED
1. Create your page in Sitecore. If your coping something (which you should), right click on the item, select copying > copy to and add the destination. Odds are the destination will be under vanity, or under vanity > landing pages. If there is a question on location ask.
2.	Once you have it where you want it, right click and select rename to give the page a new name. This is NOT the same as the page URL
3.	In the Sitecore toolbar, select Presentation > Aliases, and give your page a url. 
NOTE: it is best to give it a test URL (ie Netflix-test) as people will want to look at it as development goes on for review. This can always be changed later and the test removed from aliases to keep that area a bit more clean.
4.	Add script files and styles (for more info see [[assets | assets]]).
5.	Put page into Preview by doing the following workflow:
    * On the Home tab of the Sitecore toolbar, click on save.




