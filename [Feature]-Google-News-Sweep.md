*[Home](https://github.com/launchsquadpr/lsippublic/wiki/) > [Feature Guides](https://github.com/launchsquadpr/lsippublic/wiki/Feature-Guides) > [Google News Sweep](https://github.com/launchsquadpr/lsippublic/wiki/%5BFeature%5D-Google-News-Sweep)*

### Table of Contents
- [Overview](#overview)
- [Search Query + Results To Scrape](#search-query--results-to-scrape)
- [Saving Results](#saving-results)

---

# Overview
Google News Sweep enables the automatic collection of Google News articles for all your team's competitors at once.

The results returned are exactly what you would see if you ran the same search in Google --> Clicked News --> And then clicked Tools and chose "Sorted by date".

Google News Sweep should be used **every time before you clear out your competitor queue**. The Aylien News API alone is not enough and you must use Google to fully and accurately track competitor coverage.

# Search Query + Results To Scrape
You can edit and save the search queries for your competitors at any time. You can use all of the available [Google Advanced Search operators](https://bynd.com/news-ideas/google-advanced-search-comprehensive-list-google-search-operators/) to better filter competitor coverage.

Results to scrape are how many results you want to return for this competitor. It must be a number between 1 and 100. Please do not set the results to a high number without a specific reason. Large requests like that are more likely to get our IP address blocked by Google.

![Updating default query](https://cl.ly/0g1G3v1I0M1D/Screen%20Recording%202017-12-15%20at%2003.41%20PM.gif)

# Saving Results
- Hold `Shift` when clicking the checkboxes to select multiple results at once
- You can use the checkbox beside the competitor's name to select *all* articles for that competitor
- You can also click the blue arrow beside the competitor's name to toggle open/close their results to make it easier to sort through large datasets
- There is a running total in the bottom right corner of how many articles you've selected to save in total
- After you click Save, all selected articles are compared again your existing Competitor Queue and Competitor Saved Articles to avoid duplicates. So if you're unsure on if you've already saved something, go ahead and select it again, the LS/IP will prevent duplicates.
- After saving, all articles will now appear in your [Competitor Queue](https://github.com/launchsquadpr/lsippublic/wiki/%5BFeature%5D-Competitor-Queue) for further action.