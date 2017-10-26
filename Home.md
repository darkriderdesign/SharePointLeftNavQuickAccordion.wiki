![](https://www.concurrency.com/getattachment/Blog/October-2017/AJAX,-CSS,-Damon,-Page-Load-,-Perceived-Usabilit/Accordion-(1).gif.aspx)

# Welcome to the SharePointLeftNavQuickAccordion wiki!

The reason for this project was to solve a real world example of Page Load times in SharePoint with Structural Navigation turned on in O365.

In this particular case there were a lot of Sub Sites and Pages under various Sites, that caused the Left Navigation/Quick Launch to cause dramatically long page load times.

By turning off "View All Sites and Sub Sites" in the System > Navigation the page load times became almost instantaneous.  With the option turned off, the List still existed of Sites and Subsites, so we just made an AJAX call to the list, upon success created Bootstrap DOM and classes as needed.  Because we make the AJAX call under the user account logged in the results are security trimmed also.

*Keep in mind, you don't have to use this as just a Left Navigation/Quick Launch replacement... you could use this code on any SharePoint list you wanted and achieve a responsive bootstrap accordion of your list data.

I hope this helps the SP Community achieve great UX in SP classic pages
