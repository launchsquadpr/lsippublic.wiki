*[Home](https://github.com/launchsquadpr/lsippublic/wiki/) > [Admin](https://github.com/launchsquadpr/lsippublic/wiki/Admin) > [Add / Edit Competitors](https://github.com/launchsquadpr/lsippublic/wiki/%5BAdmin%5D-Add---Edit-Competitors)*

# Overview
1. Go to the [Add / Edit Competitors Form](http://localhost:3000/#/admin/addCompetitors) on the LS/IP
2. Open the [Competitor Onboarding Responses Google Sheet](https://docs.google.com/a/launchsquad.com/spreadsheets/d/1SNcNRZ_YuQfPWBGIRNprtAGlWZy-dvaOLUzSyM7M28U/edit?usp=forms_web_b#gid=862039376)
3. Select which team you want to add or edit competitors for
4. If it's a new team with no competitors, make sure to add the LaunchSquad team's Twitter and Facebook handles first (see the Twitter + Facebook sections in the table below for proper formatting)
5. Press the red plus button to add a new competitor for that team
6. You can also remove any existing competitors for a team by pressing the X in the upper right hand corner of the card
7. When all changes have been made press the purple Save button

# Inputs
| Input | Description |
| --- | --- |
| Display Name | Competitor's display name, it can contain spaces and punctuation. **This can't be changed later** without it being a huge hassle. (e.g. "Kibo Commerce") |
| Key Name | Camel-cased with no spaces  (e.g. "kiboCommerce") |
| Search Names | Same rules as the LS team's search names. Want to use the smallest match possible (e.g. "Kibo") |
| Site Domains | Like 99% of competitors will only have one domain, but some are weird and have multiple sites that might get linked back to. These don't include the `www.` or `http` (e.g. "kibocommerce.com") |
| Google Query | Just copy/paste whatever query best matches this competitor's results from Google |
| [Aylien News API Query](https://newsapi.aylien.com/demo) | I usually make the Aylien News API slightly more restrictive than the Google Query b/c it's way worse at understanding content (so it pulls more irrelevant results), and we also get charged for each result it returns |
| Twitter Username | Capitalization matters. You also **don't** want the @ in the beginning, just the username itself (e.g. "KiboCommerce"). If they don't have a Twitter you can leave this blank. |
| Facebook Page Name | Capitalization matters here too. Facebook is tricky because sometimes competitors haven't setup their Facebook Page properly so it includes both their name *and* the page's ID, like here [https://www.facebook.com/OroCommerce-333319140210515/](https://www.facebook.com/OroCommerce-333319140210515/). In those instances you would use the ID (333319140210515) as what you paste into the LS/IP Form. In most cases (https://www.facebook.com/kibocommerce/) you would just use the page name (e.g. "kibocommerce") |

