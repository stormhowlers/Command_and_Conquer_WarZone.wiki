In this page, you'll find the tools, methods and tests used during the Quality Assurance process.

# Index

Index goes here

## Software used
We will use the services provided by Github itself, Github issues, as well as HacknPlan. Github issues will be used for both internal and external testing. Hacknplan will be used exclusively by members within the development team.   

The procces to report a bug is called opening a ticket and every QA tester or member within the team can do it. QA manager was the one providing the correct templates that will be used during the whole development process. He will also be the one in charge to make sure every ticket is in order and correct them if there's any issues.

/foto de las templates de github issues y hacknplan

## Milestone delivery protocol

### External milestones

After discussing how and when the QA testings will take place with the manager, we decided that major and exhaustive QA testings will take place one week after every delivery, so all the requierements must be fullfilled by then.    

This QA tests in particular, will also have an external Quality Test done by people not related with the team by any means.


|Delivery|Date|QA test|
|---|---|---|
| Vertical Slice| April 22nd | April 15th |
| Alpha | May 19th | May 12nd |
| Gold| June 2nd| May 26th|

### Internal milestones
After every major feature added, such as creating buildings, troop movement, resource management etc. the team will hold an exhaustive QA testing session lasting 2h where we will make sure that feature we implemented works flawlessly and it has little to no issues whatsoever. 

This way, we don't drag bugs when implementing other features into our game. This will be done because keeping track of bugs is much easier when done in parts rather than making one before every delivery because unexpected and gamebreaking bugs that cannot be fixed could occur. 

## QA workflows

### Simplified QA workflow
/foto de lifecycle
### Workflow when performing QA tests
/foto de QA tests
### Workflow when performing Quality Tests
/foto de QT 

## Ticket parameters
### Template for Github issues

- **Title:** Explain the bug with as few words as possible

As we can see, there are 4 main categories to cover.
- **Category:** Label the bug in the category it belongs. The tags are self-explanatory.
- **Priority:** The bug will receive a priority to be fixed based on the negative impact it has on the PX or player progression
    - Gamebreaking: It severely interferes with the PX/player progression or it outright crashes the application. Needs to be fixed immediately.
    - Critical: It has a big impact but the player can still progress. Needs to be fixed within a couple of days of being found.
    - Major: It has little impact on the PX but he can still progress normally. Needs to be fixed within a week.
    - Minor: It has no impact on the PX and he can still progress but it can be spotted and frustrating to deal with. Needs to be fixed at the end of the delivery.
- **Reproduction steps:** Steps to reproduce the bug. Be as detailed as possible.
- **Reproducibility:** How often does the bug appear when applying the steps given above.
    - Always: Can always be reproduced.
    - High: High reproduction rate.
    - Low: Low reproduction rate.
    - Unreproducible: It cannot be reproduced with the steps given.


### Template for HacknPlan

HacknPlan offers more options to track down bugs and it's way more visual. This means that by just looking at the QA tab, you can get a very good overview of the listed bugs, the ones that are being worked on an their priority to be fixed.

Steps to open a ticket in HacknPlan
1. Add task -> Give it a title -> Category: QA.
2. Assign it an importance tag.
3. Fill the description with the provided template. In **Category** and **Reproducibility** mark the corresponding tag with `[]`.

- Template to fill the desciption with. Copy, paste and fill the text below:

        **- Category: ** Code/Design/Art/UI

        **- Reproduction steps: **

        1. Step 1

        2. Step 2

        3. Step 3

        **- Reproducibility: ** Unreproducible/Low/High/Always

4. Update the task as you fix it. 
- Planned: We are aware of the bug and it has all the information needed so any member can work on the bug.
- In progress: A solution is being searched by any member of the team.
- Testing: QA manager will test the solution provided. If it's not satisfactory, he will move it to the Planned tab again.
- Completed: QA manager has tested and confirmed that the bug is solved without any problems.

## Process for Quality Assurance
### Internal QA testing
A major QA testing session will be taking place one week before each delivery. This test will last 2h or until the bugs have been found and reported.

After each relevant and impactful feature has been added, a QA test will be proposed in order to make sure that the feature is implemented as cleanly as possible. This way, we don't drag bugs that should've been solved long ago.

All members are expected to be present in all the QA testing sessions.

### External QA testing

## Process for Quality Testing
