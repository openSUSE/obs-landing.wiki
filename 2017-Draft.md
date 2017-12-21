# Open Build Service Frontend Team Highlights 2017

The year is coming to an end, all the presents lie under the tree and the champaign is already cold for new years. Being the good agile folks that we are, we think this is the perfect time to reflect on how 2017 went, on the tunes and adjustments we introduced. Not only to trace the steps of our journey but also to get ideas how to become more effective in 2018.

So let's look at some of the highlights that have happened this year. Bare with us, this is a very long post, but one worth reading, promised!

<img src="https://media.giphy.com/media/j1bTUuCmIlZ4Y/giphy.gif">

## January
In January the year started off with some changes to the team, SUSE hired Evan mid-December, so he was still shiny and had this new developer smell we all like so much. But around the same time there was also the departure of Shyukri to another team inside SUSE where he could utilize his QA skills better.

Code wise the year kicked off with a Ruby 2.4 port, the introduction of property tests into our test suite and a new API route to get the GPG key and SSL certificate for a project.

It's also around the time we start to invite guests to our review meeting to expose more people to what we achieve and we start to think about how we can address the rising need to get numbers out of the OBS for business intelligence reasons.

## February
February is traditionally FOSDEM time so a couple of us went there and Christian held a talk about [Continuous Integration with the Open Build Service](https://archive.fosdem.org/2017/schedule/event/continuous_integration_with_obs/).

After FOSDEM we used the opportunity that people already where on the move to hold our first 'official' get together as a team in the SUSE headquarters in Nürnberg and kicked off the **Grand OBS Development Boot-camp** where we met a lot of our stakeholders (distribution packagers & maintainers, OBS admins, OBS customers etc.) to understand how they utilize the OBS, talked about our mid/long plans and explored new technologies.

We also integrated the backend tests into our CI cycle on Travis, refactored the build results and participated in SUSEs Hack Week 15 where everyone was busy exploring, learning new things.

## March
In March we introduced pundit for authorization into the OBS attribute system, some new [service classes](https://blog.engineyard.com/2014/keeping-your-rails-controllers-dry-with-services) for the `Project` model and [foreman](https://rubygems.org/gems/foreman) to manage all processes you need for running our application.

Henne also had his 17(!) year anniversary with SUSE, we helped run the [SUSE Students Day](https://github.com/ChrisBr/mentoring/wiki/SUSE-Students-Day) and making room for new server racks in the one of the data centers by moving the complete SUSE Studio rack to another floor in under 6 hours.

## April
This month started off with a bang when it was announced on the 1st of April that Microsoft acquired OBS to integrate it into Visual Studio ;-) On the more serious front it was release time for [2.8](http://openbuildservice.org/2017/04/07/version-2.8/) with loads of new features and fixes. We also celebrated the 3000th pull request to our repository and the 10000th CI build in Travis!

After releasing 2.8 we started adding more features to the code base. Christian enabled [peek](https://github.com/peek/peek) to profile SQL and memcache queries, Evan encapsulated all our authentication code into the `Authenticator` class and Björn added kerberos support to it.

Some of us also participated in a hands-on workshop that the openQA team held. Not long after our own [openQA test suite](https://github.com/os-autoinst/os-autoinst-distri-obs) for the appliances we ship came out of this. Learn->Implement->Repeat!

## May
In May we started to take over deployment of the [openSUSE instance](https://build.opensuse.org), shipped the the OBS 2.8.1 bugfix release, started to track flickering tests in our CI suite and introduced the job history page in the UI. We also came out with the KIWI import service in combination with the image template page as first shot at the Studio Express workflow. And additionally to all of that we started to research message queues. Phew....

It is also the month where we first started to publish [sprint reports](http://openbuildservice.org/2017/05/05/frontend-sprint-report-1/) to make it even easier to follow the OBS frontend development. At the end of the month most of us gather in Nürnberg once again to organize, attend and speak at the openSUSE Conference. We contributed eight(!) talks & workshops to the oSC17 schedule.

## June
Because someone invented the Beergarden and other summer goodies like vacation, June was a bit more quiet. Nevertheless we introduced a page to the UI where you can look up the reason why your package has been built and some of us started to hack away at a big refactoring of `BsRequest.collection` and a first stab at our `Event` subsystem.

## July
The next month we where picking up pace again. An unexpected downtime of the backend left us with 2+ million events in our queues for delayed jobs. This exposed many issues with this sub-system so a bunch of us really dived into
this. We also shipped another bugfix release (2.8.2), introduced the Studio Express repository/package list editor and made it possible to subscribe to an RSS feed for your personal notifications. To address the rising demand for LDAP support we also started to look deeper into this code and respective tests.

It was also the month where we started to make use of the brilliant [depfu](https://depfu.com/) service (Hey Florian: 💚), and the month we wrote our [first post-mortem report](http://openbuildservice.org/2017/07/04/post-mortem-1/) for failed deployments.

## August
In August we start to use [codeclimate in pull-requests](https://codeclimate.com/github/openSUSE/open-build-service), shipped another bugfix release (2.8.3) and introduced a brand new backend abstraction layer `Backend::Api`. By end of August we usually deploy 4 out of 5 week days, so we almost switched to continuous deployment ;-)

## September
The next month we introduce the concept of a **demolition squad**, 2 people who are responsible for all the repetitive tasks like issue/exception triage, package/gem updates, deployments and so on. We also collaborate with the SUSE documentation team to [refresh all our OBS books/guides](http://openbuildservice.org/2017/09/22/two-new-guides-for-builders/). Björn celebrates a full decade at SUSE and Alex starts his apprenticeship in our team and sadly it's also the month we see another departure from the team, as we all have to wish Jan farewell because he leaves SUSE. 

But it's also the month we launch SUSE Studio Express workflow to the public that we have worked on for so long! 

## October
In October we finish off the implementation of a RabbitMQ based message bus for the OBS, update the hashing algorithm of the passwords in our database and enable notifications for projects in your watchlist. 

Eduardo and Bjrön hold a [workshop at the Open Source Summit Europe](https://osseu17.sched.com/event/ByRq/workshop-continuous-integration-with-the-open-build-service-eduardo-navarro-bjorn-geuken-suse-linux-gmbh), Ana visits openSUSE.asia and Christian is coaching at the Rails Girls Workshop in Munich. 

## November
Last month the [shutdown of SUSE Studio](http://blog.susestudio.com/2017/11/shut-down-of-suse-studio-at.html) is announced, another round of innovative coding happens at SUSEs Hackweek 16 and we gather for our second workshop at the SUSE headquarter in Nürnberg. There we mostly talk about how we can replace the OBS frontend technology which is a bit dated and how to extend the Studio Express workflow. 

## December
As we spend 30% of our time in the SCRUM sprint on development tasks (refactoring, extending the test suite, write architectural documentation etc.) we introduce the concept of a *Development Owner* (additionally to the *Product Owner*) into our SCRUM. The **DO** is responsible to groom our development backlog and plan for development tasks in the next sprint.

We also start to implement the feature of uploading appliance images directly to Amazon EC2/Azure from the OBS and by today have a first prototype ready.

## 2017. A. **Lot**. Of. Stuff.
These are the highlights of our year, we for sure have been busy 🐝s. But it has been a lot of fun, we learned so much from you and from each other and we are still full of new ideas. Hence, we are very much looking forward to hack the Open Build Service in 2018!