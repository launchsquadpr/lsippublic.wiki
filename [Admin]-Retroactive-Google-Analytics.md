*[Home](https://github.com/launchsquadpr/lsippublic/wiki/) > [Admin](https://github.com/launchsquadpr/lsippublic/wiki/Admin) > [Retroactive Google Analytics](https://github.com/launchsquadpr/lsippublic/wiki/%5BAdmin%5D-Retroactive-Google-Analytics)*

This is for when you've already added a team to the LS/IP, but they've finally gotten Google Analytics access from the client. You should confirm with the client that Google Analytics access has been granted to both `aseverance@launcshsquad.com` *AND* `jharrington@launchsquad.com`.

# Web Setup
1. Open up [Google Analytics](https://analytics.google.com/analytics/web/#home/) and find the team's account you're working with
2. Click on the team's **View** you want to use. Most teams will likely have multiple properties and multiple views and it will be up to you to use context clues about which one is their main website data. Most of the time it's the one with something like "All Data" in the title somewhere.
3. Grab the **`View ID`** from Google Analytics

![Google Analytics View ID](https://cl.ly/043E0D151z0q/Image%202017-12-12%20at%207.01.51%20PM.png)

4. Open Firebase and go to path `teams/[Team Name]/googleAnalytics`
5. Update `hasGa` to `true`. This is a boolean value so true should have no quotes around it
6. Update `viewId` to what you just copied from Google Analytics. This is a string value so you should make sure it has double quotes around it when you're done
7. Still in Firebase, go to path `coverage/[Team Name]`
8. In the upper right hand corner click the vertical three dots icon and choose Export JSON. This will be your backup in case something gets messed up when running the later code.

# Checking For Custom Google Analytics Goals
Open the [Custom Google Analytics Goals](https://github.com/launchsquadpr/lsippublic/wiki/%5BAdmin%5D-Google-Analytics-Custom-Goals) page in a new tab. And follow the instructions there.

# Code Setup
1. Open VSCode
2. Open the terminal in VSCode
3. Open the file `api/coverage/retroactiveGa.js`
4. Update the team name on Line 19. You need to use the camel-cased version of the team's name as it is in Firebase
5. Double check to make sure the `addHistoricalGa()` function call on Line 21 is not commented out
6. **SAVE THE FILE**
7. In the terminal copy/paste `node api/coverage/retroactiveGa.js` and press Enter to run
8. This process will likely take a *long* time depending on how much coverage they have in there. Each article needs to take 1.5 seconds at minimum so we don't hit Google Analytics API limitations.
9. While that's running in VSCode, go to the team's coverage list on the LS/IP
10. Edit their columns so that "Sessions" is now in their Default view.
11. Once the script has finished running in VSCode you're all set.