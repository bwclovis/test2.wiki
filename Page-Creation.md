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
    * Click on the dropdown arrow under Edit, and select “Submit for Requestor Review” (leave comment blank).
    * Click on the dropdown again and select “Submit for Final Review”.
6.	Check to make sure your page is working by looking in preview – preview.www.xfinity.com/%YOURALIAS% .

### 2.2 ADDING PAGE PARTS

All current NGBF pages are built out in what’s called “Batch 2”, which allows for a more component based approach. We will take this example as creating a whole new component for the page.

1.	Right click on the page you have just created, and select Insert > Insert from Template.
2.	Most of the time you are going to want HTML content which can be found here:
/ngbf_comcast_com/Page Types/Site Section/Common/Batch 2/Content Sections/HTML Content/HTML Content.
3.	Replace the name with something more friendly (ie Voice Module) and hit insert.
4.	The first field is HTML Content > content. Click on Edit HTML, add the markup, and click accept.
5.	After the markup is added, add it to Sitecore by following the standard workflow.
6.	Click the page itself and in the Sitecore toolbar select the Presentation tab click on details.
7.	In the pop up, under base layout click on edit and then controls. 
8.	In this pop up, click on add, and select HTMLContent, which is under ngbf_comcast_com > Batch2.
9.	In the add to Placeholder, the three most used options are:
    * Top – adds component to top of page, free of any pre-defined wrapping element in the template
    * Middle – Adds to pre-defined template wrapping element.
    * Bottom - Adds to bottom but has another pre-defined wrapper that isn’t global.
      _NOTE – The one most used for new pages is top. There are several other default ones but they are set by the template and not often used for new page components such as navigationPlaceHolder and footerPlaceHolder._
10.	Make sure the “Open the Properties dialog box immediately” check box is selected and click Select.
11.	The placeholder should be filed in with your earlier selection, if not you can add it now or edit it.
12.	Under Data Source, click on Browse, path out to the component you created before, then click OK.
13.	Back on the Device editor page, move your component to the place you want on the page by selecting it and then move up button or move down button. Once in position, hit OK.
14.	Click OK again, follow standard workflow, and then test in preview. 
15.	There is more information about presentation details in How do I / What’s going on




