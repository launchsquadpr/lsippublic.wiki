*[Home](https://github.com/launchsquadpr/lsippublic/wiki/) > [Admin](https://github.com/launchsquadpr/lsippublic/wiki/Admin) > [Google Analytics Custom Goals](https://github.com/launchsquadpr/lsippublic/wiki/%5BAdmin%5D-Google-Analytics-Custom-Goals)*

When you add a new team's Google Analytics it is always good to check out which goals they have setup in their Google Analytics account and add those in. This whole process should only be done *after* you've already set them up with regular GA access. Meaning `teams/[Team Name]/googleAnalytics/hasGa` is set to `true` in Firebase.

However, it should be done ***before*** you do the Retroactive GA step.

# Finding Goals in Google Analytics
1. Open [Google Analytics](https://analytics.google.com/analytics/web/#home) and click on the team you're checking goals for
2. In the left sidebar click on Conversions > Goals > Overview
3. Near the top you'll see something that says "Goal Option:" and underneath that a little dropdown that says "All Goals"
4. Click on the "All Goals" dropdown and you should see something like this...

![All Goals dropdown](https://cl.ly/2S1S0E3k1n3I/Image%202017-12-13%20at%2010.37.38%20AM.png)

5. If they *do* have custom goals setup and those goals are actually receiving completions, keep that GA browser tab open and move onto the next section.

# Setting Up Goals in VSCode
1. Open VSCode
2. Open the terminal in VSCode
3. Open the file `api/batchJobs/addGaCustomGoals.js`
4. Comment out the `addGa()` function call around Line 22 so it doesn't run
5. Un-comment out the `addGaCustomGoals()` function call around Line 21 so it ***does*** run
6. Update the `teamName` key inside the `gaSetupObj`. Make sure you're using the camel-cased version of the team name as it is in Firebase
7. Inside the `gaGoals` array, you'll add each goal you want to track as an object with `metric` and `display` keys.
    - `metric`: Will always be `ga:goal[Number of Goal]Completions`
    - `display`: Will be what the client has labeled that goal as in Google Analytics
8. You can track a **MAX OF 5 CUSTOM GOALS**. If the client has more than 5, you'll need to choose the most useful or most completed goals to use.
9. After you've added in up to 5 goals, **SAVE THE FILE**
10. It should now look something like this...

```javascript
//Team Setup Object
const gaSetupObj = {
  teamName: 'demo',
  createGoalsView: true,
  gaGoals: [
    {
      metric: 'ga:goal1Completions',
      display: 'General Form Submissions',
    },
    {
      metric: 'ga:goal3Completions',
      display: 'General Video Playback',
    },
    {
      metric: 'ga:goal7Completions',
      display: 'Testimonial Page Interaction',
    },
  ],
};

addGaCustomGoals(gaSetupObj);
//addGa('moviepass');
```
11. In the terminal copy/paste `node api/batchJobs/addGaCustomGoals.js` and press Enter to run it
12. If it runs successfully you should see "Finished" in the terminal and it should automatically close the connection to the database
13. After setting this up, I always like to visit the team's coverage page on the LS/IP and switch to the newly created "GA All Goals" view to make sure everything is displaying correctly. There will likely not be any data in those columns until you run Retroactive GA, but just good to check that the columns are at least displaying the correct title.