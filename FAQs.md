*[Home](https://github.com/launchsquadpr/lsippublic/wiki/) > [FAQs](https://github.com/launchsquadpr/lsippublic/wiki/FAQs/)*

- [How Do I Access the LS/IP? How Do I Create An Account?](#how-do-i-access-the-lsip-how-do-i-create-an-account)
- [What the LS/IP Can & Can't Do](#what-the-lsip-can--cant-do)
- [How does the LS/IP compare to other tracking services (e.g. Trendkite, MeltWater, AirPR)?](#how-does-the-lsip-compare-to-other-tracking-services-eg-trendkite-meltwater-airpr)
- [Why Does Older or Imported Coverage Not Have All Metrics?](#why-does-older-or-imported-coverage-not-have-all-metrics)
- [What Types of Coverage Can We Add?](#what-types-of-coverage-can-we-add)
- [What Do All The LS/IP Metrics Mean?](#what-do-all-the-metrics-mean)
  - [Qualitative](#qualitative-metrics)
  - [Social](#social-metrics)
  - [Google Analytics](#google-analytics)
  - [Unique Monthly Visitors (UMV)](#unique-monthly-visitors-umv)
  - [Custom Metrics](#custom-metrics)
- [Why Do We Use Median Instead of Average?](#why-do-we-use-median-instead-of-average)
- [How do I see the influencers sharing my team's coverage?](#how-do-i-see-the-influencers-sharing-my-teams-coverage)

---

# How Do I Access the LS/IP? How Do I Create an Account?
You do not need to create a username or password to access the LS/IP. It uses Google authentication so everything is tied to your existing LaunchSquad account. Signup should take <1 min.

1. Go to [http://intelligence.launchsquad.com](http://intelligence.launchsquad.com)
2. Enter your `@launchsquad.com` email address
3. You will be prompted to sign in with your LaunchSquad Google Account
4. Once at your homepage, select which teams you are a member of from the sidebar on the left. **Make sure you don't leave yourself with 0 teams.** Leave the "Demo Team" selected if needed.
5. That's it you're all set. You can edit your teams at any point in the future as well.

# What The LS/IP Can & Can't Do
This is mean to serve as a super quick high level overview of the LS/IP's core feature. Main point with this is to make sure we're not accidentally over-promising certain features to clients.

## Can
- **Media Monitoring + Coverage Tracking:** We can say it can track across online news, print, broadcast, podcasts, syndications, etc. But that's because LaunchSquad people are able to search across those places and add it into the LS/IP
- **Competitor Tracking:** We're able to track competitor coverage and social shares. This process is not fully automated however so just be a little hesitant if agreeing to big competitors. The LS/IP can handle it from a scale perspective (like it wouldn't overload a database or anything), but it would require a bigger lift by the AC.
- **Reporting + Exporting Coverage:** Clients can get data out of the LS/IP however they want. We enable exports to Excel and Google Sheets. There's also automated PDF + Email reports built in.
- **Social Tracking:** We monitor social shares for all coverage through the LS/IP, but it's **not a social monitoring platform**. Meaning we don't monitor social platforms for mentions of the client's name or finding top influencers or stuff like that.
- **Google Analytics Integration:** We can integrate with the client's Google Analytics to track referral traffic back to their site coming from PR coverage. TrendKite, Meltwater, and AirPR all also have this feature.
- **Client Access:** Clients can access the LS/IP online whenever they want and everything is updated in real-time once the LaunchSquad team adds coverage. We don't charge for access to the base LS/IP tracking and they can have as many client accounts as they want.

## Can't
- **Fully Automated News Tracking:** We can scrape Google News, but it's a LaunchSquad person triggering and monitoring it. It's by design that the LS/IP isn't fully automated, we push the human-review layer component of it when talking with clients.
- **Shareable Web Reports:** The LS/IP can generate reports to PDF or Email, but it can't create a live report that lives on the web and clients can access with a single URL. Clients can still access the LS/IP and dashboards themselves though.
- **Social Monitoring:** Same explanation as above. We track social *shares* of coverage, but we're not monitoring the platforms themselves like platforms like Sprout Social do.
- **Views / Impressions For a Piece of Coverage:** Teams can add in Unique Monthly Visitor data for each piece of coverage via our Amazon Alexa subscription, but we (and no other platform that isn't making something up) cannot track "views/reach/impressions" on a single piece of coverage.

# How does the LS/IP compare to other tracking services (e.g. Trendkite, MeltWater, AirPR)?

The biggest differentiator between the LS/IP and other tracking services is our focus on a human review and analysis layer.

Competing platforms were designed to operate as standalone services at scale, which means by necessity they must pass many features over to automation. Whether it is news scraping, competitor analysis, publication classification, or article performance, all are done automatically with no human review.

We designed the LS/IP specifically to make sure that a human has reviewed each piece of coverage or data before it enters into the platform. This allows us several big advantages:

- **Ensure Accuracy and Completeness for Client + Competitor Coverage:** Competing services have a set number of news sites they scrape information from and pull results purely based on boolean search terms. This leads to both inaccurate results (imagine how many articles include the word “endgame” but aren’t about the cybersecurity company) *and* missing coverage as it may not be on one of their scraping sites. With the LS/IP we monitor across Google, Bing, Talkwalker, social media, broadcast hits, podcasts, press releases, syndications, and print pieces to ensure we retrieve every piece of relevant client information.
- **Additional Qualitative Data:** Because each piece is reviewed by a Launchsquad team member, we’re able to track additional information for each article that computers cannot. For example, we’re now able to monitor complex but extremely useful metrics such as tone, key message pullthrough, publication type, article classification, and audience relevance. Using these metrics gives our analysis a much deeper context than automated computer metrics alone could.
- **Built To Be Flexible:** Other platforms were built as SaaS standalone products and as such there’s a certain rigidity to allow them to operate at scale and provide a similar experience across accounts. The LS/IP, however, was designed from the ground up to serve as a *complement* to LaunchSquad’s approach to PR and treat each client’s LS/IP account with the same amount of flexibility and customization we use for their PR team.

---

# Why Does Older or Imported Coverage Not Have All Metrics?

### Qualitative Data
Imported coverage likely does not have all available qualitative data (Publication Tier, Mention Length, Tone, etc.) because not all teams were tracking a standardized set of metrics before beginning their account with the LS/IP.

### Social Data
Twitter limits their Search API to only returning results within the past 7 days. This works for newly input coverage as we store the most recent tweet ID for each article on an ongoing basis to page through results, but for older coverage we are unable to see any Twitter shares due to Twitter’s limitations.

### Google Analytics Data
While not always the case, we sometimes see older Google Analytics coverag have its metrics decided on sampled data as the timeframe includes too many visitors to return all results via the API.

---

# What Types of Coverage Can We Add?
**Submit > Article:** Submit standard online coverage

**Submit > Byline:** Submit standard online bylines

**Submit > Other:** From here you can add Broadcast, Press Releases, Print, Syndications, and Podcasts.

---

# What do all the metrics mean?
## Qualitative Metrics
These are all entered manually by a member of the LaunchSquad team ensuring accuracy and human-review for hard to decipher metrics like Tone or Publication Tier.

| Metric | Description |
| --- | --- |
| Coverage Tier | The options are `Primary`, `Secondary`, and `Tertiary`. These tiers are defined by the LaunchSquad team based both on readership of the publication as well as how relevant its audience is to that specific team |
| Mention Length | The options are `Feature`, `Paragraph(s)`, and `Sentence`. A LaunchSquad team member reads the article and parses out how much of the piece mentioned the client |
| Tone | The options are `Positive`, `Neutral`, and `Negative`. This is decided by a LaunchSquad team member after reading the article and only refers to the tone of sections mentioning the client, not the piece as a whole. | 
| Link Back | The options are `Yes` and `No`. This looks at whether the article included a link back to the client's website. Link backs are beneficial because they help boost client SEO as well as enable us to track referral traffic to the client's website via the LS/IP's Google Analytics Integration. Link backs are rare however and only 30% of coverage on average includes a link back. |
| Name In Title? | The options are `Yes` and `No`. We use this metric to help give a stand-in for "Features" vs. "Mention" when comparing client coverage to competitor coverage. |

## Social Metrics
For Facebook, LinkedIn, Google+, and Pinterest, all shares you see within the LS/IP are gotten [directly from the social platform's themselves](https://gist.github.com/jonathanmoore/2640302) meaning the shares are accurate and precise.

For Twitter however, shares listed in the LS/IP might be less than the actual amount shared on Twitter. This is due to constrains in Twitter's API and this shares issue affects all platforms and publications using Twitter's Public API. In their [Search API](https://dev.twitter.com/rest/public/search), Twitter purposefully does not return *all* tweets matching a search **and** does not return any tweets older than 7 days. 

This combination means that although Twitter shares within the LS/IP are as accurate as Twitter allows them to be, they might not represent the **full** amount of times a specific piece of coverage was shared.

It's important to note however that those missed Twitter shares represent a very small percentage (typically < 3%) of total Twitter shares, and only come into play for articles getting over ~1,000 shares or entered into the platform more than 7 days after the initial publication date.

## Google Analytics
Google Analytics is a tool that tracks a client's website traffic and what people do once they arrive. By integrating the LS/IP with Google Analytics, we’re able to track visitors to the client's website from articles that included a link back to the site. Each of the metrics below are accessed directly via the [Google Analytics API](https://developers.google.com/analytics/devguides/reporting/core/v4/) and display the information only for users that clicked on a link directly from an article, not traffic to the client's site as a whole:

- **Sessions:** How many people visited the client's site directly from clicking on the link within that article.
- **Average Time On Page:** Of those referred visitors, what was the average length of time they spent on the client's website website.
- **Bounce Rate:** The percentage of referred visitors who “bounce” or leave after only viewing one page on the website.
- **Pages / Session:** "Pages Per Session." How many other pages of the website these users visited on average. This is basically how "deep" into the client's website they went.
- **Goal Completions All (if applicable):** [Google Analytics Goals](https://support.google.com/analytics/answer/1012040?hl=en) are set up by the client and are custom defined within their Google Analytics setup. They’re used to measure how often users complete specific actions (e.g. Account creations, e-book downloads, careers page visits, etc.). The Goal Completions All metric adds up completions across all client-defined goals from users sent from this piece of coverage. If no goals are defined, this will display as zero.

An important caveat to keep in mind with Google Analytics PR Referral Traffic is that we are only able to directly track a very small subset of users. On average, only 30% of coverage typically includes a link back to a client's site, and even when a link is present many users will access the site in other ways (i.e. by Googling the company or entering its URL directly) which cannot be attributed directly to a specific article despite still originating from coverage.

## Unique Monthly Visitors (UMV)
Unique Monthly Visitor information within the LS/IP is taken from [Amazon's Alexa](https://www.alexa.com/) service. It must be manually entered for each article so it is likely not included for most teams or most coverage.

It is important for both teams and clients to know that **UMV IS NOT A STAND IN FOR IMPRESSIONS OR REACH**. Both "impressions" and "reach" are made-up, inaccurate PR metrics that are impossible to calculate without seeing a publication's internal traffic monitoring tool. Using UMV as a stand-in for them is disingenuous and leads to no useful analysis or decision making.

We as a company should never conflate UMV and impressions/reach and we should guide clients away from seeing them as a key performance indicator.

## Custom Metrics
Each team within the LS/IP is able to define their own set of "Custom Metrics" that they want to track that are specific to that team.

While we track standardized Qualitative, Social, and Google Analytics metrics across all accounts, Custom Metrics give teams the ability to track and analyze more flexible metrics that might only be applicable to that account.

Common Custom Metric are "Driven vs. Organic", "Publication Type", "Client Contact Mentioned", and "Key Message". Teams can have an unlimited number of custom metrics, and all answers to these metrics are input manually by a member of the LaunchSquad team when submitting a new piece of coverage.

---

# Why Do We Use Median Instead of Average?
Both median and average/mean are designed to help give insight into the "central tendency" of a dataset. Mean works well when the dataset has a large sample size and few if any outliers. However, that is very rarely the case for coverage within the LS/IP which sees an uneven distribution of social shares rather than following a more bell curve pattern.

For situations like that, the median is the better measure of what's *actually* the central tendency of a dataset and gives teams a more accurate understanding of what level of shares, sessions, etc. to expect.

---

# How do I see the influencers sharing my team's coverage?
The LS/IP can track social shares for each piece of coverage, but it doesn't have a way of knowing how important the people sharing it are. 

However, whenever you click on an article and go to the Social tab of the dialog, you're able to click on any of the platforms to open the shares for that platform in a new tab. From there you can manually scan through and see if any influencers or large accounts shared your coverage.

![clicking on social shares](https://cl.ly/1O3i1O410o3H/Screen%20Recording%202017-12-15%20at%2010.01%20AM.gif)