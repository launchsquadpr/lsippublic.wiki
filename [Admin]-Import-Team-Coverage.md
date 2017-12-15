*[Home](https://github.com/launchsquadpr/lsippublic/wiki/) > [Admin](https://github.com/launchsquadpr/lsippublic/wiki/Admin) > [Import Team Coverage](https://github.com/launchsquadpr/lsippublic/wiki/%5BAdmin%5D-Import-Team-Coverage)*

Importing coverage is super annoying to do, but hopefully I've gotten most existing teams on the platform already and most going forward should be new teams without existing coverage trackers.

This is also why I'm so insistent on getting teams onboarded *before* their launch so that way we're not importing their coverage afterwards. If a team has old coverage from a client's other agency they want imported feel free to recommend against it since it wouldn't have full qualitative or social data anyways so what's really gained by having in it there for all the extra work and headache on your side.

All that being said, if a team *needs* coverage imported, here's how.

---

# Cleaning Their Existing Tracker
During the onboarding process the team should have duplicated their existing tracker, given you write access, and include the link in the onboarding form

1. Sort the sheet by date in ascending order
    - Check the first and last dates after sorting because a lot of times people will enter a date wrong (e.g. `11/13/2107`) and you'll notice the odd ones after sorting the sheet properly
2. Set the formatting on the date column to `Format > Number > Date` so it looks something like `11/13/2017`
3. Change each of the column headers to their proper names in the database. Spacing and capitalization matter here. The most common ones you'll use are
    - `date`
    - `title`
    - `publication`
    - `author`
    - `title`
    - `formSelect`
    - `umv` (make sure your format this column so there's no commas in the numbers)
    - `audienceRelevance` (this is publication tier. The options are [3,2,1] with 3 being primary tier)
    - `mentionLength` (The options are 3 = Feature, 2 = Paragraphs(s), 1 = Sentence)
    - `tone` (The options are 1.1 = Positive, 1 = Neutral, 0.9 = Negative)
4. If the team has custom metrics tracked in their sheet you'll need to
    - Change the column header to the `modelName` you provided for that custom metric when submitting the team's form
    - Change each answer to one of the answers you provided when submitting the team form. Spacing and capitalization matter when matching these answers so make sure it's exactly like how it is in the database
    - If they provided multiple answers for a row, separate them with a semi-colon (e.g. if they had a `publicationType` custom metric and one row had multiple answers, you'd combine them like `Tech; Business; Trade`)
4. Make sure there's a `formSelect` column and there's an entry for *every* row
5. Use the Find & Replace feature to remove any UTM codes (`?`) and tracker IDs (`#`) from the URLs column
6. Remove any blank rows and rows with a blank URL from the sheet
7. For any rows where the `formSelect` is Print or Syndication, cut and paste those into a separate tab. You'll need to add those manually via the LS/IP

# Download CSV And Prepare Script
1. Once their existing tracker has been cleaned go `File > Download... > Comma-separated-values`
2. Rename the downloaded file to `[teamName].csv` (e.g. `corvil.csv`, `sog.csv`). This *must match* the `teamName` you provided for this team when submitting the New Team LS/IP form
3. Open the LS/IP folder `/api/importing` on your computer and remove any old `.csv` or `.json` files in there
4. Move the downloaded `.csv` file into the `/importing` folder
5. Open your code editor and open the terminal
6. In the terminal, type `cd api/importing` to move into that folder
7. Open the file `importCoverage2.js`
8. In that file, change the `teamName` variable on `Line 26`
9. Change any custom headers the team may have on `Line 25`. The capitalization must match exactly how its model name is in the database and what you set its header to in their coverage tracker

# Run Scripts
### runOnceAtStart()
- Go to Lines 28 & 29 in the `importCoverage2.js` file
- Comment out `mainImportFunction()` and uncomment `runOnceAtStart()` MAKE SURE TO COMMAND S after every comment change!
- In the terminal type `node importCoverage2.js` and press Enter
  - This will run the `runOnceAtStart()` function. It should generate `success.json` and `toImport.json` files in the "importing" folder and will say "Finished the runOnceAtStart() Function" in the console when it's done
  - When it's done you can press `Control+C` in the terminal to kill the process

### mainImportFunction()
- Now go back and comment out `runOnceAtStart()` and uncomment `mainImportFunction()` so it's what will run this time
- The `mainImportFunction()` runs in batches of 50 articles so that way you don't potentially run into API limits. If a team has hundreds of pieces of coverage I'll sometimes wait 15 min in between a couple batches and do something else so that way you don't hit those limits
- Once you've uncommented `mainImportFunction()` type and run `node importCoverage2.js` in the terminal until you've gone through each piece of coverage from their tracker
- It will automatically store completed rows in that `success.json` file so you don't need to keep track of that. Just keep running it in batches until it says there's 0 left to complete.

# Delete Completed Files
- Once all coverage is imported you can delete the `.csv` and `.json` files created in the "importing" folder. This way they don't get input into Github and take up space

# Commit / Push Through GitHub
- After you delete the .json & .csv, jump into GitHub and check the recently uploaded file
- Write a new summary as "added [team name] to LSIP" and then commit and push