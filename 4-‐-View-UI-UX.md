ScavengAR Quest is designing their UI to have a lightweight and fun interface where users can directly interact with the core features of the app without stress. Below, you can see a more detailed overview of ScavengAR Quest's UI.

# UI/UX Flow Map
The UI/UX Flow Map below shows the interaction between the various screens in the ScavengAR app.
![flow diagram](https://github.com/zjweiss/arscavhunt/assets/70495470/ab8a620c-c715-405b-9278-189e78abd6f1)


**Figma Prototype: [here](https://www.figma.com/file/8AkaE1k5yiSikk7Nfqgzpu/eecs441?type=design&node-id=0-1&mode=design&t=O98CP3numabVzmZD-0). must request access**

# UI/UX Interviews
We initially proposed a UI design and conducted usability studies with U-M students to elicit their feedback on our design, and determine ways to improve it. Below are the qualitative and quantitive results summaries of our usability interviews. We also have the raw footage attached below:


## Qualitative Usability Study Findings
<img width="904" alt="Screenshot 2023-11-11 at 4 14 54 PM" src="https://github.com/zjweiss/arscavhunt/assets/70495470/98fb5098-85a3-436e-b503-efd849a3b882">

## Quantitative Usability Study Findings
<img width="898" alt="Screenshot 2023-11-11 at 4 15 24 PM" src="https://github.com/zjweiss/arscavhunt/assets/70495470/8e05e2f4-2071-46a5-82ea-996dc61ff292">



## Individual UIUX Interviews
<b id="docs-internal-guid-d50052a1-7fff-df95-06f9-fef46de555c6" style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-weight: normal;"> 

Tester | Recorder | Test Participant | Video Link
-- | -- | -- | --
Zach Weiss | Shaan Patel | Zhaoyuan Liang | https://youtu.be/JgbWEvc_vtY
Zach Weiss | Shaan Patel | Dylan Revsine | https://youtu.be/y9EzyMxqxVc
Zach Weiss | Rohan Nagavardhan | Mike Poon | https://youtu.be/NZIOttrFr-4
Zach Weiss | Abbie Tooman | Vanessa Kang | https://youtu.be/OljKBBOovdU
Rohan Nagavardhan | Abbie Tooman | Lasya Mantha | https://youtu.be/4xHlHrH8Jjc
</b>

## Best of Moments
Link: [https://youtu.be/HXhO797vdoE](https://youtu.be/HXhO797vdoE)

# UI/UX Design
**Given the findings in our usability study, we knew that we needed to make changes to our UI to improve it for our app's users.** Users found some of our navigational features counterintuitive and found it hard to navigate to/from some of the pages. Some of the major improvements that our final UI design included are a navigation bar on the bottom of every page, back buttons on every page, and being more specific about when the user is verifying their location.

Below, we will dive in deeper on each of the main areas of the app and focus on how the "core" UIUX" features work and not smaller UIUX features such as back buttons or the bottom tab bar.

## Quest Management

### Homepage
Main Pain Point: **Users struggled with finding and selecting quests.**

How does the new design solve this pain point?
* Prioritize available quests and highlight currently in-progress quests rather than in-app notifications.
* Make it explicit which quests are active with a progress indicator and section in the feed.
* Move notifications to the top, and added an indicator to softly indicate to the user that events have occurred during their inactivity.

### Quest Details
Main Pain Point: **Users were confused by which subquests were complete and which ones weren’t**

How does the new design solve this pain point?
* Adds a simple status under the header to indicate how many have been completed, and how many still need to be completed.
* Adds a check indicator at the top of each subquest card to explicitly indicate whether a quest has been completed or not.
* Adds a visual component to each subquest (thumbnail picture)

![FINAL UIUX-5](https://github.com/zjweiss/arscavhunt/assets/70495470/1e7c3dc1-8f27-4c53-a907-a7c0b458f177)

## Location Info + Verification

### Location Details
Main Pain Point: **Text-dense, too much information tied up in sentences**

How does the new design solve this pain point?
* Adds tags to show highlights about each subquest location
* A brief description of the subquest
* Clear call to action that allows users to indicate they’ve arrived or successfully completed a subquest

### Location Verification
Main Pain Point: **30% success rate when asking users to verify their location**

How does the new design solve this pain point?
* Make it explicit that they must click a button to verify their location 
* Add a visible green indicator to show that the GPS location is verified

![FINAL UIUX-2](https://github.com/zjweiss/arscavhunt/assets/70495470/2a901194-9b4f-4ec9-a65c-7aacdb4bf4ef)

## Leaderboard + Rewards
Main Pain Point: **Users found the page overwhelming and didn't like how the reward page was only accessible through the leaderboard**

How does the new design solve this pain point?
* Simplified the design of the page to make it more readable for users
* Redesigned rewards page to match rest of the simplified UI design
* The rewards should be generally accessible from anywhere in the app

![FINAL UIUX-3](https://github.com/zjweiss/arscavhunt/assets/70495470/58be7da1-9f4e-4902-8768-7616737db88f)

## Miscellaneous (Account Management)
Main Pain Point: **Users found the account management pages confusing, as they didn't know what info was required**

How does the new design solve this pain point?
* Split up pages to eliminate confusion of what is required
* Moved the notifications page from the home screen to a separate page

![FINAL UIUX-6](https://github.com/zjweiss/arscavhunt/assets/70495470/1ee9f7f3-c153-4d17-aed8-daed1c22241c)

## Login Page
As logging into ScavengAR Quest is not one of the core features of this app (but it is crucial to complete other operations), we implemented a basic "login" screen (seen below) that allows users to login just by inputting their username.


<img src="https://github.com/zjweiss/arscavhunt/assets/70495470/b2e4997d-30d9-472b-881c-5cb1b1bffc3c" height="500">


