# Summaries of Sprint 2
## Ahmed Elalamy
Implementing the maps fragment was really uneasy at first. I lost a lot of time trying to debug fragments and activities that were not working. When I just decided to start from scratch without using any previous code from the bootcamp is when things started to flow correctly. I maybe should have done this sooner.
Once this was resolved, the google maps API is quite well documented and the tutorial and code provided is quite easy to follow, understand and reuse. Some issues happened with the location permission when resuming the fragment, but it only took me a couple of hours max to debug.
An issue that I encountered and that a lot of people seem to encounter as well has been testing the API and so I tried to use a ViewModel as much as possible and I tested that ViewModel instead.

Overall and considering how much time and pain I endured to come to what I have done, I am proud and I can't wait for what's next! 

## Albert Troussard
This sprint went pretty well since I was able to complete all my tasks but I underestimated the time to do the part related to the front-end. Also I spent a lot of time dealing with bugs I spent hours on for little result which was very frustrating.
Overall, I'm happy with the work I have done in this sprint and looks forward for the next sprint!

## Hugo Miranda-Queiros

Implementing the bottom navigation bar was straight forward for the code and architecture, but I underestimated the time it took for the UI part because it was tricky to find a way change the colors of the navigation buttons when we clicked on it. Concerning the local storage of the pictures the time estimate was more accurate and overall everything went fine when implementing this feature. 

## Luca Mouchel
I didn't manage my time as well as I thought I would. The tasks took more time to debug or to set up rather than coding so that's something I learned and can improve for future sprints. Otherwise, my tasks weren't too complex to implement, I needed to think of many edge cases for the login and profile creation but now everything works smoothly.

## Thomas Houhou
My week's tasks took way more time than originally planned. Even though the implementation initially seemed straightforward: just using google lens API and Wikipedia API; this turned out to be more complex.
I first realized that Google Lens didn't have an official API and that the provider we planned to use was just acting as a proxy, using an unofficial HTTP endpoint. For performance purposes, the best implementation was thus to directly fetch the unofficial google lens's endpoint and parse the HTML ourselves, in order to get the scanned art's name. 
Then, came the Wikipedia API. I once again realized that it wasn't that efficient and provided only a little information (i.e. only Wikipedia summary). As we need more information for the upcoming feature of 'badges', one solution that came to my mind was to use OpenAI ChatGPT's API instead. I therefore fully implemented it and tested it. From my tests, this looked quite promising! Nevertheless, some concerns about its reliability as well as some performance issues finally made me step back (at least for this sprint), and attempt to implement the art's description through Wikipedia instead. However, as the Wikipedia API wasn't that good and since we needed more information than just the summary, I finally took the decision to retrieve the information through the classic Wikipedia HTTP endpoint (non-API), and parse the HTTP response's HTML (in the same way as unofficial Google Lens endpoint), in order to extract as much info as I could from it. This parsing took, once again, quite a time, since many regular expressions were required, as well as much unexpected string formatting. The inconsistency of the art's information fields in Wikipedia also didn't help and forced me to make the choice of temporarily leaving the Architecture-like arts (presenting the most inconsistencies) with not that much information in their description, and therefore focusing on sculptures and paintings instead.
Besides that, I made the mistake to focus too much on my personal task and omitted to review at least one colleague's PR during this sprint.
Overall, this second sprint made me realize how difficult it is to expect a particular task to last a given amount of hours and reminded me to not "tunnel vision" on my task.


## Ugo Balducci (Scrum Master)

Implementing the camera was less easy than I expected, due to the new Camera2 API that complexifies the process. I also had trouble with Cirrus tests as their emulator does not have a camera, leading to poor code coverage. So I might have underestimated the time it took me to debug it and find solutions for my problems, but now I am more efficient in simple tasks like the Help Button I did. 

As for my scrum master task, it is sometimes hard to gather the team with our schedules so we sometimes talk more than a simple stand-up meeting but I think that in order to keep a good overview of what is happening, this is not bad. I also was greatly involved in the team's activity so I wasn't able to finish all my tasks, there is one that I will need to postpone to the next sprint.

# Team summary

We made good progress on the app functionalities, we have to keep on this way. However, for the next sprint, we need to tackle the branch merge earlier in order to have more time to be prepared for the demo. We also had a lot of trouble with testing some features, maybe if possible during another sprint, we will need to improve our code and tests to be more sure of what we have done.
Finally, we needed more than just standup meetings to coordinate, but I think this can be explained by the fact that we still have core features to think about and design.