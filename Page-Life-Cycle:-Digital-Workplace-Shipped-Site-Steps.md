# Digital Workplace Shipped Site Steps

## Getting Footer Markup template
Retrieves FooterMarkup.html and appends it to the footer of the Digital Workplace Master Page.
Added after Load User Language Settings

**Events fired:**
* /loader/onexecuted/

## Display Site Logo
Retrieve the Site logo image and add it to the master page.
Added after Get Loading Template

**Events fired:**
* /loader/onexecuted/

## Initialize Search Page
Binds Events on the Search Page.

**Events fired:**
* /loader/onexecuted/

## Initializing Rail
Retrieves Rail Items from Cache or Rail_AK list if the cache is empty.
Added after Fetching User Properties

**Events fired:**
* /loader/onexecuted/

## Initialize Search Fields
Bind the Search Fields within the Digital Workplace Master Page to the Site Search
Added after Load Dashboard Widgets

**Events fired:**
* /loader/onexecuted/

## Set Department Site Color
Retrieves the Department color and sets the department css to use it.
Will only run in a subsite. Added after Getting Interchange LoginURL if the user is logged in, else it is added after Index Page Data

**Events fired:**
* /loader/onexecuted/
