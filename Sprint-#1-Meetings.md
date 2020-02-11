# PO Meeting #1

## Summary

* Prototype is approved
* PO happy with progress
* Wants to **prioritize **the Internal Floor **Path finding** development, toughest challenge
* Also to **prioritize ****accessibility options**
* Can add management, User profiles, business metrics, and more! Sky the limit


***


## Transcript

Monday, 13th January, 2020
Scribe: Daniel Wiktorczyk

* 	Intro to team
*	Using Flutter
> Functional Mock Up, approved!
*	USB: 1st epic
* Want CI added
*	Implement Feature branches soon
*	CI for unit tests
> As PO, mostly interested in UI, 
*	Base google maps widget, switch
> People with disabilities: add specific routes! Preferable
*	Looking into Android accessibility options, we will fill the gaps
*	For example, seeing 3D version, but using 2 fingers, make map 3d or not 
> TEXT TO SPEECH desired, COLOUR BLINDNESS support
*	For directions, we suggest elevator support
*	Do all in the search
> How to make internal routes?
*	We will design floor plans, mock, simple as pssible
> How to distinguish apart from other Concordia building?
*	We will have colour scheme,
> Have boarder colours. On click, POP UP, more info on building
> Option to enter, see floors, implement this
> See a floor view, room view, CLICKABLE ROOMS POP UPS
*	1s sprint, we wanna focus on documentation, CI working, highlight buildings,get graphical assets ready
*	Base navi, protect Google keys, single sign on
> Was thinking on POI, go through path, prioitites: FIRST nearest path INSIDE building
> User finds location, go into room, 
>MUST SUPPORT finding path inside building, much more complicated for next building
*	Must be done properly, we want to prep the algo
> This is the challenging part, hey, listen bruh
> Any pre-reqs stopping you? 
*	We want architecture to become flexible
> Isn’t reasonable to start with shortest path algo? Aggregate diff steps? 
> POI ARE LEAST PRIORITY
> TOP PRIORITY: FIND SHORTEST PATH
> Accessibility: Add easy paths, easy searches
> Start with interior of building using sortest path, spend some time, 
> Initial part of UI
> We just have from  building to next, I see other view, 
*	We will have search options and destinations
> Add interested Events to user  what’s happening near you? OPTIONAL / bONUS maybe? 
> Many interesting thing to add
> Financially more valuable, revenue model for it
> Statistical part for managers to see use and activity 
> Whenever a student is searching for something, METRIC, why? 
> Core app: free
> Connect small businesses? Small percentage of revenue
> Priority: the algo, mandatory req, interested in seeing accessibility as a research task! 
> VERY OPEN to explore other features!

> Get attention, think we have the potential! ! Seem to be v organized, good experience, 

* Login, google calendar, IS sign in NEEDED? 
> Make a dummy user! Don’t need to ask every user to sign into google
> Make profile for each user…? For managers later on
> Prioritize accessibility
> Customize diff things for each user? Extra stuff
> Getting close to elevator, track location height, change floor, option for user to see diff steps: first take elevators, which path? Stairs, escalators? Visible in diff view
> JUST SUPPORT Concordia supplied svl maps!!!!! 

> Support more details on each floor later!
> Having 2 fixed views, 
> Offline access to initial and final view of where to go
> More easy for you to implement by refereshing views when going in out of buildings? View changes? Also NICE. User friendly

> Hard to implement? API is tough? We can only use 2 separate views to reduce complexity

> Discuss views as we implement it, adding layers, overlays, 
> Prototypes are the best for PO
> Wireframes are ok if not so many details
> Wants clickable protoypes

***

***

# PO Meeting #2

## Summary

***

## Transcript

PO Meeting #2 Notes

Us: Italics
PO: Normal

How we will run the meeting, 
Discuss Research
We completed our sprint #1, finished al points

Which app for mockups? 
Invision

Demoing on Jake’s phone
Moving on to Mockups: 
Notifications
Sync with Google Calendar

Previous step, Login? Necessary? 
Nope, login as guest. Just no access to schedule feature

Search, find specific rooms, navigation method, 
Decide to go somewhere else, Shuttle Schedule? When’s the next bus?
Next class feature, syncing
Where did you get this view?  flow inconsistency? 
Only shows you the last class?
No, other classes also
You have a limit? Nope. Just for that day. Good!

Other option called campus, includes all applicable buildings, POI
You have different buildings? In the main view, can you switch between two campuses?
Yup

Also added elevator, we made personas
These people with these disabiltiies, shows them a list on the same floor? How about outside? What can they see? 

We don’t wanna discriminate in options for accessibility. Good

How do we do shortest path for accessibility? E.g. need of elevators? 
We will add options, e.g. using most elevators
Then you can have another option, idk, disabled person should have option “use elevators”
I wanna see settings
Here’s the mockup
What options do you wanna add? Accessibility? 
For next sprint, we will explore it more in depth
Also thought about hotstops, filters for showing POI such as washrooms
Maybe some hotspots are not relevant  filter
OK, but for the POI, do we have search options? 
Will have, search will be very powerful
Search itself will give filtering options? E.g. only restos on map
Any other options? 
Only customizing things for the user, maybe at some point COLOUR SCHEME  themes? 
Colour for now is GOOD

Google maps can go to dark mode for dark view
Can we have a dark mode toggable? 
Sure
Actually put this into settings in Google itself!

Our plan for sprint 2: complete requirements on teacher’s list
Get pop up building info on touch on map
To complete list of buildings
Floor maps: actually having them
Get shortest path algo, todo in this sprint
Code coverage
Graphic design
Do you support mix of indoor and outdoor directions? E.g. two rooms, diff buildings… can show all paths to user? Do you have a view for that? 
Nah, don’t have that view yet, only indoor
At the end, need to integrate these two views!  reviews mockups
What you’re getting here are not the steps yet
There’s a way of getting the indoor, not yet the full outdoor

How do you want this view to be?
Mix these two together. Left, more graphical; Right, … option to see different steps
For now, directly takes you to the map, doesn’t show the steps
Good to have these steps
Since accessibility, make these steps AUDIBLE, settable in settings
Sprint 3, we will have many features done already, we can focus on accessibility
We WILL have these mockups ready for you!
Can also make these lists more interactive, e.g. user can define new POI, schedule diff activities at destinations they wanna go to, e.g. from class A to B, schedule in favourites, select it at a diff time
Would this update google calendar (their?)
Yay a sure
Can be different types of destinations too, can choose one, then show the path
Rn, you have the classes in the same day only, located …
When you click the menu
As a scheduler, you can schedule anything there

How about the POI view, you had a menu? It dividies diff things here? 
Basically, you want to add another block in the schedule? 
Can the user click a place on the map and plan their schedule? 
We update from their google calendar? 

Let’s say the user has this in their list, they should have optimal path for…
You said not possible to add / delete something…? 
Well if we schedule another block like this… 
Add blocks through UI of application, BUT shouldn’t it be just from their google calendar? 
You should think about it? Search for something here… 
We’re concerned about read access
Maybe you can put something, e.g. from scheduler, you can have a + option, give you a, if diff views, give user to select these, from the date selecter, + from here, 
You want us to read AND write? 
Yes.
Dan: we’re gonna wait on that actually, from the teacher
Ok, go do that
You need to offer FLEXIBILITY, you think they’ll be restrictions? 
We aren’t sure yet
You can shoot me EMAILS on this feasibility, esp. scheduling details
Can we get confirmation on direction focus for sprint 2? 
FIRST: look at yourself on map
INDOOR
OUTDOOR 
Next class
In these user stories, you defined these? OK, that’s GOOD, you can prioritize now
You have indoor in there? YES
Think you can implement indoor? 
Yes, but we esimtated at 13 story points, so we will try to get as much done, e.g. data structures and views
We will start with the buttons
You have this back and forth, you will complete all of them after the 3rd spritn? 
We have 15 min left--------------------
All this you showed me, Invision is good, on the app itself you haven’t implemented anything that works yet, colour seems a little different. It’s the same?? Your version looks better, haha , 
Mockups are to be ahead of the app ofc
Ah, so this is where you want your app to be, good
Hmm doesn’t show direcctions yet eh? 
Correct, sprint 2 will focus on directions
Google API doesn’t provide the typical navigation features already? E
Some, not all. 
Separate APIs, won’t give us their secrets on it yet
Should define functionality yourself, then use APIs later
For example, the indoor view, can you terack the user using Google APIs? Yes. Really? 
No guarantee on showing yourself on the map in real time, not reliable as we know of
Performance issues? 
Google maps has built in location service, GPS, 
Even most devices aren’t accurate, might be wrong side of the street
Could build path, then restrict yourself to the path 
Mhmhm
So did you think about the user going from floor to floor? ? 
For now, manually, 
Perfect 
Do you need to implement the parts related to the steps? When the user selects floor to floor, you need to show user all those steps. 
Good ideas, but consider indoor outdoor combos. Show in all cases same view? Should have access to this direction list
I like the expansion of steps, interactable, v nice
Elevators as unique steps! 
Info about paths
	We should add scenarios to demo, eh, e.g. typical journey, to show nodes and trvel
Do more research about navigation steps
How about automated steps vs manual? 
For one floor, not too complicated to find path for the user themselves

Email for calendar and issue

***