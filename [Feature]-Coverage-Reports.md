*[Home](https://github.com/launchsquadpr/lsippublic/wiki/) > [Feature Guides](https://github.com/launchsquadpr/lsippublic/wiki/Feature-Guides) > [Coverage Reports](https://github.com/launchsquadpr/lsippublic/wiki/%5BFeature%5D-Coverage-Reports)*

### Table of Contents:
- **[Selecting Coverage Highlights](#selecting-coverage-highlights)**
  - [What Are Highlights?](#what-are-highlights)
  - [Shift + Click To Select Multiple At Once](#shift--click-to-select-multiple-at-once)
  - [Adjust Table Sort + Columns](#adjust-table-sort--columns)
- **[Editing Content](#editing-content)**
  - [Changing Text](#changing-text)
  - [Adding Hyperlinks](#adding-hyperlinks)
  - [Removing Blank Rows](#removing-blank-rows)
- **[Exporting to PDF](#exporting-to-pdf)**
- **[Copying to Email](#copying-to-email)**
---

# Selecting Coverage Highlights
## What Are Highlights?
You no longer have to display *all* coverage for your team or competitors within the report. You can now select "Highlights" to call out specific articles, while the remaining coverage will still get included in the share of voice chart or summary stats.

In the images below you can see I selected 3 of 5 articles to call out as Highlights. Only those 3 articles show up in the coverage section, but the "Pieces of Coverage" and "Social Shares" metrics reflect data from *all* 5 articles.

![Selecting Coverage](https://cl.ly/0L3w2i0d3Y12/Image%202017-12-07%20at%205.01.59%20PM.png)
![Displayed coverage](https://cl.ly/1Z2o2F2o0t0w/Image%202017-12-07%20at%205.02.47%20PM.png)

## Shift + Click To Select Multiple At Once
Just like normal coverage you can hold `Shift` when clicking a checkbox in the table to select multiple articles at once.

![Multiselect](https://firebasestorage.googleapis.com/v0/b/impact-3dbf6.appspot.com/o/wiki%2Fmultiselect.gif?alt=media&token=965cc03f-359f-416a-9330-9a077194225d)

## Adjust Table Sort + Columns
This is for the tables where you select your team and competitor highlights:

### Sorting
This is decided by the option you selected on the Initial Settings screen

![Sorting options](https://cl.ly/3B0w3z2E201W/Image%202017-12-07%20at%205.18.45%20PM.png)

### Table Columns
The table columns are set by the columns in your **Default View** for your coverage and competitors. Use the "Customize Columns..." feature to change which ones appear.

![Table columns](https://cl.ly/220M160o2W1p/Image%202017-12-07%20at%205.19.46%20PM.png)

*[Back to Table of Contents](#table-of-contents)*

# Editing Content
## Changing Text
You aren't able to drag and drop anything, but basically all elements of the page are now editable. You can add, edit, and delete text wherever you'd like. These changes will appear in both Email and PDF exports, but **won't be saved** if you reload or close the dialog window.

![Editing content](https://firebasestorage.googleapis.com/v0/b/impact-3dbf6.appspot.com/o/wiki%2FchangingText.gif?alt=media&token=4721b5dd-48a1-425a-a282-47338473bdb7)

## Adding Hyperlinks
Adding hyperlinks is a little annoying, but it works ok once you know the flow. The steps are:

1. Copy URL
2. Paste URL into text input
3. Select the text you want to add a hyperlink to
4. Click the hyperlink button

![Adding hyperlink](https://firebasestorage.googleapis.com/v0/b/impact-3dbf6.appspot.com/o/wiki%2FaddHyperlink.gif?alt=media&token=fbea3117-658e-4fab-8952-dc18a7be2767)

## Removing Blank Rows
The HTML of the report is super weird to allow it to work in email programs, so sometimes you'll end up in a situation where you've deleted all the text from a row/paragraph, but it won't let you backspace anymore and the blank row is still there.

![blank row](https://cl.ly/453v3f373j1c/Image%202017-12-07%20at%205.51.50%20PM.png)

To clear that blank row:
- Keep your text-caret where it's at in the blank row
- **Right-Click** on the flashing text-caret and choose `Inspect` in the right-click menu
- This will open the web console and you'll see a bunch of HTML in there
- Inside the web console you'll see a bit of code highlighted. That's what you just right-clicked on
- Look a little above the highlighted code. You're looking for a piece of code that starts with **`<tr`**
  ![](https://cl.ly/223R380C020b/Image%202017-12-07%20at%205.57.41%20PM.png)
- **Right-Click** on the **`<tr`** row in the console and choose **Delete Element**

![clear blank row gif](https://firebasestorage.googleapis.com/v0/b/impact-3dbf6.appspot.com/o/wiki%2FclearBlankRow2.gif?alt=media&token=ba19af53-bc67-46b9-a7df-c58c8863f4f6)

*[Back to Table of Contents](#table-of-contents)*

# Exporting To PDF
- Once you've finished editing the report to your liking, click the purple PDF button in the lower right hand corner
- It will load for 5+ seconds and then download the PDF file to your computer
- The report creation dialog does not close itself after the download; that way you can make any additional edits if you notice an error in the PDF file

![Export to pdf](https://cl.ly/1r190M152j2F/Image%202017-12-08%20at%2011.31.32%20AM.png)

*[Back to Table of Contents](#table-of-contents)*

# Copying To Email
1. Click the pink Email icon in the lower right hand corner of the report dialog
2. This will copy the report to your clipboard and you can `Command+V` paste it into Gmail's new message compose window
3. You can type stuff into the email before and after pasting, and once you've pasted the report you can edit it in the email window just like normal

There are a few things to keep in mind when copying the report to deliver in an email:
- You must paste into **Gmail's compose window**. It can't be Google Inbox, Apple Mail, or Google Docs. I don't know why those other programs won't parse the HTML correctly, but I just know it doesn't work when you paste it there
- You must use Gmail's **old compose window**. If you have email extensions like Mixmax, you should see an option in the upper right hand corner of the new email modal that says "Use old Gmail compose" (or something to that effect). If you paste directly into the Mixmax new message modal it will get messed up

![Copy to email](https://cl.ly/0924272F0o39/Image%202017-12-08%20at%2011.38.48%20AM.png)

*[Back to Table of Contents](#table-of-contents)*

