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