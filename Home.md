## ![](https://raw.githubusercontent.com/MrCurtis/image_locator/master/static/images/AirTriage_small.png) Welcome to Air Triage development

> Laptop/tablet software to rapidly play through footage from a drone flight
> and enable an operator to pinpoint relief needs quickly on a map
> ___

1. See our [2-minute presentation](http://www.slideshare.net/slideshow/embed_code/31039531)
2. Read about [where we are now](https://geekli.st/JamesO/we-built-air-triage-at-hack4good-05-london-and-won-2nd-place)
3. Dive into the [[Requirements]] Document

### Problem
When organisations like [Médecins Sans Frontières](http://www.msf.org/) and other [NGOs](http://www.dec.org.uk/) arrive in a country that needs humanitarian aid [it is chaos!](http://www.worldvision.com.au/Libraries/Typhoon_Haiyan/Tacloban_after_Haiyan.jpg)
Teams of people in their hundreds arrive with thousands of tonnes of supplies to distribute but the problem is knowing which areas are high priority; areas that have [no clean drinking water for example](http://give2asia.org/wp-content/uploads/2011/12/philippine-flood-2-1024x707.jpg) need to be quickly identified and are [likely to be beyond the horizon of where you can reach by truck](http://static1.businessinsider.com/image/52823af0eab8eaba499f9e8f/heres-what-typhoon-haiyan-means-for-the-philippine-economy.jpg).
Often the best approach is to [hire a helicopter](http://darkroom.baltimoresun.com/wp-content/uploads/2013/11/REU-TYPHOON-PHILIPPINES_-760x506.jpg) and fly over in order to assess priority.
But as you can imagine helicopters are expensive, not always available, take time to arrange and it is not the best use of a heavy-lifting resource that could be dropping aid.

### Solution
A brilliant inexpensive solution is to fly an [unmanned micro helicopter (aka 'drone') with a camera](https://twitter.com/frathgeber/status/432678606721286144/photo/1) to capture aerial photographs. [This drone costing less than £400](http://www.meetup.com/UK-Hackathons-and-Jams/photos/19984412/332249242/) (including [GoPro camera](http://gopro.com/cameras/hd-hero3-white-edition)) is ultra-portable (airline hand-baggage) and has the power to provide mission critical data from areas over a range of up to 20km. These budget devices have already been used successfully however the photographs and the [ArduPilot](http://ardupilot.com/)'s [Mission Planner](http://planner.ardupilot.com/) [.KMZ log file](http://planner.ardupilot.com/wiki/downloading-and-analyzing-data-logs-in-mission-planner/) need to be manually cross referenced to understand where the picture was taken and then manually transcribed onto a map.

### Project
We built a solution to automate this; a web app to enable the NGO to rapidly flick through the photos see where on a map the picture was taken and use keystrokes to annotate the map with the priority of that location so they can deploy the appropriate resources in the right places. This web app can be installed on a laptop to operate without any Internet connection. 

### Please contribute
* The hackathon demo is a Python/Django app
* See the [[Requirements]] Document for what we really want to do (but couldn't in 36hrs)
* See our current projects in the [Milestones](/MrCurtis/image_locator/issues/milestones) and add your own
* Clone the code from `git@github.com:MrCurtis/image_locator.git`
* Talk to [Rob](/rfinean) about what you're doing