*[Home](https://github.com/launchsquadpr/lsippublic/wiki/) > [Team Guides](https://github.com/launchsquadpr/lsippublic/wiki/Team-Guides) > [How To Add Your Team To The LS/IP](https://github.com/launchsquadpr/lsippublic/wiki/%5BTeam%5D-How-To-Add-Your-Team-To-The-LS-IP/)*

If you're setting up a new team at LaunchSquad this entire process should take <10 minutes. If you're setting up an existing team with past coverage it should take 15-30 minutes. But either way the setup process **should be completed within 2 weeks** of initially reaching out. 

When everything is complete you will submit it through [this Google Form](https://docs.google.com/a/launchsquad.com/forms/d/e/1FAIpQLSfkgyyEn2-9M-DwwtteIZy38t08ssByIcJvcrgmKCCENdciIQ/viewform). Most teams keep a running Google Doc as they go to hang on to info before submitting.

If you have any questions during the process please reach out to [Adam Severance](mailto:aseverance@launchsquad.com).

### Steps
1. [Get API Keys](#get-api-keys)
2. [Decide on Publication Tiers](#decide-on-publication-tiers)
3. [Decide on Custom Metrics](#decide-on-custom-metrics)
4. [Prepare Your Existing Coverage Tracker](#prepare-your-existing-coverage-tracker-for-import)
5. [Submit](#submit)
6. [Next Steps](#next-steps)

---

# Get API Keys
### SharedCount
- Go to [SharedCount](http://www.sharedcount.com)
- Create an account using **your team's alias as the email** (e.g. corvil@launchsquad). Use whatever password you want
- Go to your Account Info page and grab the API Key
![](https://s3-us-west-2.amazonaws.com/notion-static/orOWhbGOTlisIseiaI9P_Untitled)

### Twitter
- Go to [https://apps.twitter.com](https://apps.twitter.com) and sign-in with your personal Twitter account
  - *This does not give the LS/IP or any apps you create read/write access to your personal Twitter*
- Click the **Create New App** button in the top right
- Use this information when filling it out:

| Input | Info |
| --- | --- |
| Name | Can be whatever you want. I typically make it something like `teamName_LS` (e.g. `americanGiant_LS`) |
| Description | Also doesn't matter. I usually put "Tracking social shares" |
| Website | Copy/paste the client's website URL. Make sure it includes the `http://` part in the beginning or it will give you an error |
| Callback URL | Leave that part blank

- Check the "Yes, I agree" button and click **Create Your Twitter Application**
- Once it's been created, click on the "Keys and Access Tokens" tab
- Grab the `Consumer Key (API Key)` and `Consumer Secret (API Secret)`. Make sure to note which is the key and which is the secret in whatever doc you're storing info in until submitting.
![](https://s3-us-west-2.amazonaws.com/notion-static/nqo52qKqSy0hiV5vk3Nv_Untitled)

# Decide on Publication Tiers
- Teams usually stress about this too much. **It should be really easy and take under <5 minutes**
- You don't need to run publications by the client first, and you don't need to wait for everyone on the team to add publications or look over everything.
- Just generate an initial list with 3-5 publications per tier and end there. Every time you submit a new article it will automatically save its tier if it's not in this initial list, so you'll be covered going forward as well.
- You will need **THE DOMAINS** of your publications. That means **do not** include the `www.` or `http://` bits at the beginning of the URL and don't include the publication name
- Below is an example of what it should look like

| Primary Tier | Secondary Tier | Tertiary Tier |
| --- | --- | --- |
| nytimes.com | venturebeat.com | alleywatch.com |
| bloomberg.com | entrepreneur.com | pymnts.com |
| hbr.org | qz.com | siliconangle.com |
| recode.net | | vator.tv |
| | | slashgear.com |

# Decide on Custom Metrics
Here's what we track by default in the LS/IP:
- Publication Tier
- Mention Length
- Tone
- Link Back
- Name in Title?

But we also recommend adding your own custom metrics to track things more specific to your team. When adding a custom metric you should include:
- **Name:** Ex: Publication Type
- **Answers:** Ex: Tech, Business, Local, Trade
- **Include For Competitors:** Ex: No (this is asking if you'd like to track this custom metric for all competitor coverage too)

You can add however many custom metrics you would like. Below are some of the most popular and it's recommended you add at least one or two:
- Driven vs. Organic
- Publication Type
- Spokesperson Quoted
- Subject of Article
- Customer
- Launch Name

# Prepare Your Existing Coverage Tracker For Import
If you're adding a new LaunchSquad team and they don't have an existing tracker you can skip this step.

Otherwise follow in the instructions below to get your team's tracker cleaned and ready to go:
1. Go to your team's existing coverage tracker in Google Sheets
2. Go to `File > Make a Copy...`
3. Name it **`Your Team Name` LS/IP Coverage Import**
4. Uncheck the box "Share it With the Same People" in case your old tracker was shared with the client
5. Click **Ok** to create a duplicate
6. In the newly opened duplicate click the **Share** button in the upper right and set it to "Anyone at launchsquad.com with the link **can edit**"
7. Scroll through your coverage and delete any blank rows or articles without a URL
8. Create a new column called `formSelect`. You must have an answer listed in this column for *every* row. Your options are:
    - `article`
    - `byline`
    - `print`
    - `broadcast`
    - `podcast`
    - `syndication`
    - `pressRelease`
9. Once you've filled in a `formSelect` answer for every row you're all done

# Submit
Once all the above steps are complete go to the [LS/IP Onboarding Form](https://docs.google.com/a/launchsquad.com/forms/d/e/1FAIpQLSfkgyyEn2-9M-DwwtteIZy38t08ssByIcJvcrgmKCCENdciIQ/viewform) and submit the information.

Once you've submitted the information through the form, email Adam— with the team you are submitting CCed— to let him know it's been completed.

# Next Steps
Adam now has everything needed to add your team to the LS/IP and it typically takes 1-2 days turnaround to get them setup and ready to go.

In the meantime you can begin working on next steps to further improve your team's LS/IP use:
- [Getting Google Analytics Access From the Client](https://github.com/launchsquadpr/lsippublic/wiki/%5BClient%5D-Getting-Google-Analytics-Access-From-the-Client)
- [Setting Up Competitor Tracking](https://github.com/launchsquadpr/lsippublic/wiki/%5BTeam%5D-How-To-Add-Competitor-Tracking-For-Your-Team)
- [Sharing LS/IP Access With The Client](https://github.com/launchsquadpr/lsippublic/wiki/%5BClient%5D-LS-IP-and-the-Client-Full-Timeline#client-handoff-meeting)