![CATS](http://university.rubymendicant.com/images/landing.png)

## About the Hackfest

As I am sure most of you already know, this is a three day event starting Friday (Oct 21) and officially ending 23:59:99 UTC Sunday (Oct 23) night. If you haven't already, you can get more details and signup at [projects.mendicantuniversity.org](http://projects.mendicantuniversity.org/hackfest.html).

## About Mission of Mercy (The organization)

The Mission of Mercy is a one or two-day clinic in which portable dental stations are set up in a large public arena and dental screenings and services are provided at no charge to those who attend. Historically, demand for these clinics has been so intense that individuals often stand in line, as early as midnight, to receive the services. In the USA half of the states run Mission of Mercy clinics.

Here is a video of the 2011 Mission of Mercy clinic I helped run in CT - <http://www.youtube.com/watch?v=aGAEtleugnk>

## About Mission of Mercy (The software)

I wrote the first version of Mission of Mercy for the 2009 Connecticut MoM (Short for Mission of Mercy) clinic. It was only my second rails app so I am sure you can all appreciate how bad it probably was. Then in 2010 I re-wrote most of it from scratch and I've been making modifications to that ever since.

Please take a few minutes and read through this clinic flow document: https://github.com/jordanbyron/mission_of_mercy/wiki/Clinic-Flow

This will give you a much better understanding of how the clinic, and the software, works.

## Getting Setup

I've tried to make setup as simple as possible. The README contains all the information on how to get up and running:

https://github.com/jordanbyron/mission_of_mercy

Just a few notes:

- Right now we are on Ruby 1.8.7, so be sure to start with that
- The rake setup task is new and isn't perfect. If it fails, file a ticket for me, and then continue setting up using the manual instructions
- All passwords are set to "temp123" by default. If you want to change this, edit the db/seeds.rb file before running setup

## Tasks for the Hackfest

I use the GitHub issues tracker for both bug and feature work. There are [three milestones](https://github.com/jordanbyron/mission_of_mercy/issues/milestones) which I have created for this weekends event. The most important milestone is the [Ruby / Rails Upgrade](https://github.com/jordanbyron/mission_of_mercy/issues?milestone=1&state=open). These three tasks are our first priority. 

**How to work on a task**

1. Assign yourself to the ticket. If someone is already assigned, ask if they need help or pick another task.
2. Create a topic branch on your local fork and start writing some code.
3. Once you have something to look at, create a pull request.
4. If something you're changing requires an update to the README, be sure to do that!
5. The group will take a look at your code and discuss it on the pull request.
6. Once the task is completed, and tests are green, it will get merged in and the ticket will be closed.

I don't think any of you are brand new to git / OSS, but if anything here sounds scary or confusing please let me know. I'd be more than happy to walk you through all of these steps.

## The BIG Upgrade

As I mentioned above, I'd like to tackle the Ruby, Rails, and MiniTest upgrade today. This is going to be the most challenging work we do all weekend. I believe the Ruby and MiniTest upgrades can be done by a two people, one for each task, and started on the Rails 2.3.x base project. However the Rails 3.1 upgrade will need several people to help out and should be coordinated by a single person. If there are any volunteers for leading that task please assign yourself to the Rails upgrade ticket. If you'd just like to help with the upgrade make a comment on that ticket.

I've never done a Rails 2 => 3 upgrade of this size before, so if anyone knows of any articles / resources that are helpful, please also post those to the ticket.

---

I think that is more than enough to get us started. As I said above, I am super excited to finally get working. I'll be around most of the day today, and all day Sunday. Greg (gregory_brown@letterboxes.org) will be covering for me on Saturday as I will be away most of the day. 

Happy Hacking .... [For Great Justice!](http://www.youtube.com/watch?v=qItugh-fFgg)
