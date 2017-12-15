*[Home](https://github.com/launchsquadpr/lsippublic/wiki/) > [Admin](https://github.com/launchsquadpr/lsippublic/wiki/Admin) > [Add New Team to LS/IP](https://github.com/launchsquadpr/lsippublic/wiki/%5BAdmin%5D-Add-New-Team-to-LS-IP)*

The three main parts of adding a new team to the LS/IP are:

1. [Enter data from spreadsheet responses](#enter-data-from-spreadsheet-responses)
2. [Import coverage](#import-coverage)
3. [Add / Edit competitors](#add--edit-competitors)

Check out the sections below for information on each part. Note that not all teams require all parts.

# Enter data from spreadsheet responses
1. Open VSCode and startup a local server by running `nodemon`
2. Open the [LS/IP New Team Page](http://localhost:3000/#/admin/newTeam) and [Onboarding Google Form Responses](https://docs.google.com/a/launchsquad.com/spreadsheets/d/1zaMfDXpls9PAe79AU2Oyp6tdFADzqgfDUWzcJG2ZDQA/edit?usp=drive_web) in separate windows
3. Select the new team you want to add from the dropdown in the Google Sheet
<img src="https://cl.ly/0K3a1a3J0d0P/Image%202017-11-30%20at%205.35.36%20PM.png" width="600">
<br><br>
4. Enter the information from the spreadsheet into the LS/IP form.

Here's a rundown of what each of the metrics mean in each section...

## Basic Team Info

| Question | Description
| --- | --- |
| Display Name | How the team's name should be displayed within the LS/IP. This can include spaces and formatting and stuff (e.g. "Society of Grownups") |
| Key Name | This is essentially the team ID. It can't be changed later and it can't be a duplicate of one already in the LS/IP. It should be camel-cased, no spaces, and no special characters. It can also be a slightly shortened version of the Display Name (e.g. "sog" for "Society of Grownups") |
| Team Domain | The client's website domain. This is used to automatically map client signups to the correct team. Teams can currently only have one domain. Don't include the `www.` or `http` parts. It should be something like `corvil.com`,`americangiant.com` |
| Client Email Template | This is typically (*but not always*) the same as the team domain above but sometimes clients have a different email format so double check with the LS team. This should be something like "@corvil.com" |
| LaunchSquad Team Email | The team's Gmail alias (e.g. `corvil@launchsquad.com`) |
| Logo Hex Color | Use a color picker and select the client's main color. I typically pull their main or accent color from their logo. If there's no good one there I'll check out their website and see which accent color they used on their buttons or to highlight links when you hover over them |
| Google Query | [Click here](https://www.google.com/search?q=placeholder&tbm=nws&source=lnt&tbs=sbd:1&sa=X&ved=0ahUKEwjql7r61OfXAhVRyWMKHYCZBQQQpwUIHQ&biw=1276&bih=680&dpr=2) to open a Google News search page and test out a Google Search for this client. The query you provide here will be what is the default when the team does a Bookmarks Google News Sweep. You can use all the `""`, `AND`, `OR` stuff you'd use in a normal Google Search |
| Regular & Square Logo | Download the logos from the Google Sheets links and then re-upload here |
| Team Tags | These aren't really used anywhere so don't stress about them. I'd add in a few general ones, but teams typically add like a thousand super specific ones that aren't useful |
| Team Search Names | Make sure you're using the smallest possible match name here. This match name is what's used when it tries to scan through the text of the article and it loops through the article text for *every* name you put in here. So if you put in "Amazon" and "Amazon Music" it would give double matches because "Amazon" would be found inside the search for "Amazon Music" as well. The main reason we have this option is for team's that could be referred to in multiple ways (e.g. 1-800-Flowers, 1 800 Flowers, 1800Flowers). Capitalization doesn't matter here but spacing does |

## Custom Team Questions
People don't read the onboarding form correctly so their custom questions are typically in the wrong format so you may have to parse out the answers.

The main thing to watch for here is to not let in custom questions that are already tracked via our default qualitative metrics. So if they enter a custom metric that's like "Feature vs. Mention" you can ignore that one since it's already tracked via our "Mention Length" metric.

When you click "Add Question" here are the metrics:

| Label | Description |
| --- | --- |
| Question Test | Can have any spacing, capitalization, etc. here; this is what the end user will see (e.g. "Driven vs. Organic"). I try to keep these from getting *too* long here because remember they'll show up as labels in the charts and can mess up text wrapping and stuff |
| Model Name | This is the question's ID within the database and similar to `teamName` above it must be camel-cased, unique (to this team), and have no special characters (e.g. "drivenOrganic") |
| Include For Competitors |  Flip the toggle if the team wants this question displayed in their competitor queue as well |
| Add Answers | Add whatever answers they provided. Make sure the capitalization and spacing looks nice since these will be displayed as labels in charts as well |

## API Keys
- When pasting the Twitter + SharedCount keys from the spreadsheet make sure to check there's trailing spaces before or after them, I've seen a few times where people accidentally leave a gap when entering into the Google Form
- After you've pasted the Twitter Consumer Secret, press `Tab` and the Twitter Access Token will be filled in automatically
  - If it doesn't fill in properly you should double check with whoever submitted the form initially for that team. There's been a couple times where they've copied their API keys incorrectly from Twitter

## Google Analytics
- If the team has given your email address permission to their GA account toggle the switch here
- The View ID is found in [Google Analytics](https://analytics.google.com/analytics/web/#home) and is just numbers, no letters. Make sure you're using the specific *view*, not the property ID
- Basically every team will have multiple views. You want to look for the one that says something like "Main" or "Filtered" or something like that. If you're not sure which to use, have the team check with the client to confirm. We can only track one View for a client so we want to make sure we're using their main one that will house all traffic coming to the site.
![](https://cl.ly/131d471p0433/Image%202017-12-01%20at%209.53.10%20AM.png)

## Top Publications
These are pretty self-explanatory to copy over. The main things to watch out for:

- Teams including the same publication twice
- Leaving the `www.` and `http` in front of the domains
- Having quotation marks or blank lines around the pubs when copying from the Google Sheet

If a team doesn't include any publications for a specific tier just make up some fake website that would't exist so that tier's array can still have some content in it. Like if they had none in the secondary tier I'd just include something like `madeupplaceholdersecondary.com`. Main thing is to just not leave any of the tiers blank.

## Select Team Members

- This is where you add members of the LaunchSqaud team so that this new team you're adding automatically shows up on their homepage.
- To find who's on the team I create an event in Google Calendar and add the team's alias as a guest. Once you've added them as a guest you can click the dropdown arrow by the name to see all members of that alias. **You don't actually have to send the event invite**, you just need to be at the screen to add guests
- If someone on the team doesn't have an account, don't add their email in the Select Team Members section. But I'll typically call that out in the email to the team saying something like "Hey it's super quick to create an account and view your new team, you don't even need a username or password".

--- 

# Import Coverage
This was getting super long so I split out Import Coverage into a separate page. [Importing Coverage Page](https://github.com/launchsquadpr/lsippublic/wiki/%5BAdmin%5D-Import-Team-Coverage)

---

# Add / Edit Competitors
This also got its own separate page. [Add / Edit Competitors](https://github.com/launchsquadpr/lsippublic/wiki/%5BAdmin%5D-Add---Edit-Competitors)