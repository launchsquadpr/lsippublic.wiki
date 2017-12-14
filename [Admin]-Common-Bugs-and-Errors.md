Here are the most common bugs I've run into with the LS/IP that are fixable-ish on your end. If there's one main thing I'd repeat for all of these is just have the person wait 10 min, reload, and try again. The most common reasons a specific function will fail (*especially* for any Google News Sweep stuff) is that either the LS/IP or Google News had a lot of traffic at that exact moment and the request timed out.

### Common Bugs and Errors
- [The LS/IP Won't Load for a LaunchSquad Person](#the-lsip-wont-load-for-a-launchsquad-person)
- The LS/IP Won't Load for a Client
- The LS/IP Won't Load for Anyone
- An Article is Showing as Super Old in the All Time Coverage Timeline Charts
- Google News Sweep Won't Work
- Some Articles For a Specific Team Won't Submit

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

Have them update Google Chrome on their computer to the newest person. They can reach out to Emily or Steph if they need the admin password on their computer to be able to update.