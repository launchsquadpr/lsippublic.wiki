*[Home](https://github.com/launchsquadpr/lsippublic/wiki/) > [Admin](https://github.com/launchsquadpr/lsippublic/wiki/Admin) > [Common Bugs and Errors](https://github.com/launchsquadpr/lsippublic/wiki/%5BAdmin%5D-Common-Bugs-and-Errors)*

Here are the most common bugs I've run into with the LS/IP that are fixable-ish on your end. If there's one main thing I'd repeat for all of these is just have the person wait 10 min, reload, and try again. The most common reasons a specific function will fail (*especially* for any Google News Sweep stuff) is that either the LS/IP or Google News had a lot of traffic at that exact moment and the request timed out.

### Common Bugs and Errors
- [The LS/IP Won't Load for a LaunchSquad Person](#the-lsip-wont-load-for-a-launchsquad-person)
- [The LS/IP Won't Load for a Client](#the-lsip-wont-load-for-a-client)
- [The LS/IP Won't Load for Anyone](#the-lsip-wont-load-for-anyone)
- [A Team's All Time Coverage Chart Looks Wrong](#a-teams-all-time-coverage-chart-looks-wrong)
- [Google News Sweep Won't Work](#google-news-sweep-wont-work)
- [Some Articles For a Specific Team Won't Submit](#some-articles-for-a-specific-team-wont-submit)

---

# The LS/IP Won't Load for a LaunchSquad Person

## Possible Fix 1: Check If They Have Teams Selected
1. Open Firebase and go to path `launchsquadEmployees`
2. Press the plus button in the upper right hand corner to open all nodes
3. `Command+F` search for the LaunchSquad person's name
4. Check to see if they have a `teams` node within their user node. A normal user should look like

```json
"1NNynjvUZH7c5qBM2"
  "announcements": {
    "20170727_competitorCoverage": true
  },
  "name": "John Doe",
  "teams": [
    "0": "demo",
    "1": "corvil",
  ]
```
5. If they **do** have a `teams` array, skip to Possible Fix #2
6. If they **don't** have a `teams` array, you should add it in manually
7. Hover over their userId node (that long string of characters above `announcements`) and press the plus button
8. For Name, put `teams` and for value put `["demo"]`
9. Press Enter
10. This should now add a `teams` array for this user. Have them reload the LS/IP and see if that fixed it for them
 
## Possible Fix 2: Update Google Chrome
I have no idea why, but certain versions of older Google Chrome browsers throw a weird error where they get mad about a trailing comma on certain lines within the LS/IP and crash when trying to load. It's not *all* older versions of Chrome, just one or two certain builds that I've run into with like 4 or 5 people.

Have them update Google Chrome on their computer to the newest version. They can reach out to Emily or Steph if they need the admin password on their computer to be able to update.

# The LS/IP Won't Load for a Client
## Possible Fix 1: They Didn't Verify Their Email
Follow the steps in the [Manually Verify a Client Account](https://github.com/launchsquadpr/lsippublic/wiki/%5BAdmin%5D-Manually-Verify-a-Client-Account) page and check to see if that's the issue.

## Possible Fix 2: They Don't Have the Proper Client Email Format
1. Open up Firebase and go to path `teams/[Team Name]/clientEmail`
2. Find the email of the client that is unable to access (you usually have to talk to the LaunchSquad team to get that)
3. Check to see if their email matches the format of `clientEmail` within Firebase. Sometimes you'll get a situation where the client has shared the LS/IP link with someone in their organization without telling anyone, and that person they shared with has a different email format for some reason.
4. If they ***do*** have a different email format and the team has confirmed this person should have access, go to the Authentication section of Firebase (from your left sidebar) and search for their email.
5. Delete their existing account from the Authentication section in Firebase
6. Follow the steps in the [Create a Custom Client Account Page](https://github.com/launchsquadpr/lsippublic/wiki/%5BAdmin%5D-Create-a-Custom-Client-Account)

# The LS/IP Won't Load for Anyone
The LS/IP has gone down a few times due to outages in the two main services we use: Heroku and Firebase.

If the LS/IP isn't loading for *anyone*, you should check out:
- [Heroku Status Page](https://status.heroku.com/) and [Firebase Status Page](https://status.firebase.google.com/) to see if there's a reported outage
- You should also search for "Heroku" and "Firebase" on Twitter to see if anyone else is tweeting about issues in that moment. I've found that Twitter usually has reports sooner than it officially appears on their status pages

If there is a reported outage on either of those platforms, there's nothing you can actually do to fix it or bring the LS/IP back faster, but it is good to know what's going on and to let people know what's up.

Both Heroku and Firebase are major services used by a ton of large scale applications, so I've never seen them go down for too long. The longest the LS/IP has ever been out is like 20 minutes when Heroku was experiencing some issues, so just let teams know it should come back soon as you keep refreshing the status pages and the LS/IP to see if it's working again.

# A Team's All Time Coverage Chart Looks Wrong
I tried to catch most of these when I released the new dashboard features, but teams keep entering dates wrong so this will likely keep happening.

Sometimes you'll see the charts in a team's "Breakdown" section of their dashboard look like this with all of the useful parts of the line chart scrunched to the right and a bunch of 0 dots on the left:

![Coverage charts](https://cl.ly/1n3A3R1C0k2n/Image%202017-12-14%20at%2010.04.41%20AM.png)

This is because the team has entered one or more pieces of coverage with the wrong date, usually somehow set to a date like 20-30 years ago.

You'll need to hover your mouse over the older dots until you find the time period with 1 piece of coverage. Click on that time period dot and then click on the article so you get its dialog.

Look in the URL bar and get the article's ID; it's the bit after `&article=`. Open Firebase in a new tab and go to path `coverage/[Team Name]/[Article Id]`.

In another tab, open the article's URL and check what the *actual* date is supposed to be. Enter that new date into the `date` key in the opened Firebase tab. Make sure you don't overwrite the entire date format in Firebase (you want to keep the end bit between T and Z) just change the year-month-date part to the proper date.

Head back to the open LS/IP dashboard tab and reload to see if that fixed the chart issue. Note that there might be *multiple* articles with incorrect dates and you'll have to track down and update them all before the charts get back to normal for that team.

# Google News Sweep Won't Work
This will likely be the #1 error you get messaged about. I unfortunately don't really have a good answer here, just sometimes it doesn't work. It's not like a random bug crashing it every so often, just sometimes either the LS/IP or Google News or Heroku or something is overloaded in someway and it takes too long to load all the competitor pages so they'll get a "Request Timeout" error.

The first step is to have them wait 10-15 min and then reload and try again. If it keeps happening for them on that day, you should open VSCode and start your local server and just run the Google News Sweep from your computer, it won't crash on  your local server. I've had to do that for some teams before that are tracking like 8+ competitors and are trying to load 50 results per page. I run the Google News Sweep on my computer and then just select everything to go to their queue so they can deal with it there.

# Some Articles For a Specific Team Won't Submit
If a team is running into an issue where a specific article won't submit properly (but other still work), there's a few things to check.

First step is to open VSCode, start nodemon, and then test out submitting the article yourself from localhost for that team. Make sure you're testing out submitting it through their team, not through the demo team. Keep an eye out on the logs in VSCode when submitting to see what errors might pop up.

The #1 reason I've seen for this happening is that the client accidentally removed Google Analytics access to `jharrington@` email address, so now every time the team tries to submit an article with a Link Back it won't work because it can't properly access GA anymore.

To test this, try submitting an article with Link Back set to No. If that works ok, try submitting the same article with Link Back set to Yes. If you get a Google Analytics error back in VSCode (usually a 403 Permission Denied error), that's a pretty good sign it's the Google Analytics issue described above.

To fix this you should:

1. Go to Firebase and path `teams/[Team Name]/googleAnalytics` and switch `hasGa` to `false`. This will allow the team to submit those articles even if they include a Link Back, it just won't attempt to get GA data anymore
2. Tell the team to reach out to the client and have them re-grant access to `jharrington@launchsquad.com` and `lsipadmin@launchsquad.com` because those likely got removed by accident
3. Once GA access has been granted back, go into Firebase and switch `hasGa` back to `true`
4. Finally, you should go to the team's coverage list in the LS/IP and find any articles with a Link Back submitted during that period where you turned GA off
5. For each article, click on it to open its dialog and then click the "Refresh Metrics" button. That should force a refresh and add GA data back in for that article.