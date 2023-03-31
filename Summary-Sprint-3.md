# Summaries of Sprint 3

## Ahmed Elalamy (Scrum Master)

I started this sprint by getting us rid of all the bootcamp code that we weren't going to need anymore. This took me the time that I expected as it is not too complicated, but some dependencies needed to be removed too which took a bit of time to sort.

Then I focused on creating an interface for the OpenTripMap API that we'll be using to fetch places on the map. I had hoped to be able to implement a basic provider and two decorators: a retrying one and a caching one. I was able to do both the basic and the retrying one, the latter being a bit complicated because the java version we are using with android studio doesn't contain necessarily a lot of updated functions that we studied in SwEng. It already took me 2 more hours than anticipated and the caching one needed way more thinking and conception than I could do in the rest of the time allowed (when to refresh? Should we fetch by tiles? etc...), which is why I hope it will be done later on. For now, we just display the ones around the user, without ever refreshing them.
I had a lot of useful reviews from my peers and addressing them took me more time than anticipated too.

Overall, I feel like my time was better estimated and managed than the last sprint, and even though I did not accomplish everything I thought I would, I still produced some quality tested code of which I am very proud.

## Albert Troussard
I'm happy with the work I have done this sprint since I was able to implement 2 nice features: the settings page and the connection between the firebase authentification and the active user. Even though I was not able to do the last task I was supposed to implement, which is the feed display, I am still satisfied with my progress.

Moving forward, I will focus on completing the feed display task and continue to learn and improve my skills and time estimation. I'm excited to see what else I can achieve in the next sprint and beyond.  

## Hugo Miranda-Queiros
This sprint I implemented the leaderboard backend and UI. For the backend it took me some time to get used to Firebase and query the database correctly but I got something working quickly. However what I really underestimated was the time it took me to achieve a good UI with a list of users and also I spent a lot of time to set up the Firebase emulator locally and on the CI in order to improve the code coverage and that is mainly what took me most of the time. With this experience next sprint I will be careful to not underestimate tasks that much anymore.

## Luca Mouchel
My tasks this sprint weren't very hard to implement and everything went smoothly and the expected time to implement them was well set. My main task was to implement the search page where we can look for users and then display their profiles when clicking on them. Overall, I'm happy with my work, however, I ran into several issues with some tests in regards to the database that were tedious to resolve and that still need some attention in the next sprint.
## Thomas Houhou
On my side, this two-week sprint was very interesting as it actually led to the application's primary feature of displaying to users a insightful description of the art they just scanned. 
In addition to that, I also worked on making the descriptions of architectures/monuments more robust, through the complementary use of OpenAI Chat GPT's API, since it was found that Wikipedia's HTML didn't allow easy parsing (through regexes) due to its lack of consistency. Even though it wasn't originally planned this way, OpenAI has also been found very useful for determining the art's score (based on its popularity), which thus was the 3rd feature I implemented during this sprint.

Once again, I underestimated my sprint tasks' time. I actually find this task very difficult, as it requires, probably more than initially imagined, very clear insights into the path we're going to take to solve our issue.

Overall, I'm still happy to participate in this coding adventure and find much joy in meeting up with my mates every week :).

## Ugo Balducci
I started working on my task a bit late during the sprint but I overall achieved what I expected. I had to postpone some features I implemented to wait for the testing architecture to be done next sprint. I also exceeded the 13 hours of code, but I had multiple tasks that were very different and I took some time to refactor the UI as an extra.

I gained some experience on backend infrastructure for the firebase database, which helps me review PRs more easily, but I prefer to work on the UI. That is why next sprint I will do some UI tasks as well as some refactoring.

As far as the time estimation is concerned, some tasks took fewer time (especially when repeating a previous one), others were longer due to some adaptation time.

# Team summary

Overall the team is working well together. During standup meetings, people seem to make a lot of progress and when they are blocked, most of the time they already know who works on what, which helps them move on quicker. There are still some time estimation issues, but I feel like it is getting better progressively.
In terms of implemented features, it looks like we're right on track, and I hope most of the core features will be done in next sprint, so that we can start focusing on gamification and smaller aspects of the app.
