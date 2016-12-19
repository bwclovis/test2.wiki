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
