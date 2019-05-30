# Product Overview

From the needs assessment:

> Tupaia is a data aggregation, analysis and visualisation platform that is already being used across six countries in the Pacific region. We propose to expand the functionality of the platform to begin collecting data on immunization coverage, fridge temperatures and commodities.
Specifically, (1) we’re partnering with mSupply to build a vaccines module in desktop and mobile, including live temperature monitoring from clinic fridges, (2) Digitizing immunization programmatic data collection and (3) aggregating this information on our multi-country Tupaia platform.
Our district managers will get to work and be able to view live temperature feeds from all their clinics, they’ll receive timely notifications about facilities missing immunization targets and they’ll be able to focus their limited resources on responding to issues in real time.

It sounds like they are trying to build a data visualization tool that integrates with a popular(?) logistics tool called mSupply and allows you to easily view and report on the data being generated from your logistics tool.

# Intro Call

== Current situation

This section helps us understand where each team is at the moment.

. What is your product elevator pitch? (i.e. describe project in 2-3 sentences)

It's a health data aggregation and visualization platform that pulls from mSupply and DHIS2.

. What milestones are you currently working towards?

 - Collecting data from various project deployments
 - Building out dashboards, etc.
 - Moving to a projects based platform
 - Integrating RapidPro/SMS services

Specifically within BMGF is the cold chain monitoring

Out for 2 years now.

. How much of your project is currently open source?

About 50%. 

 - Data collection platform and the server behind it are not open source.

 - Tupaia is open source so the visualization.

. If you could grade how well your team does open source, what grade would you give yourself and why?

out of 0 - 10 they are a 2. They publish their code online. Their online code is actually a mirror and their internal code and project management is done internally. They occasionally contribute to other repositories.

. Any open source challenges that are already on your mind?

Capacity: Additional work of maintaining a community would add to the work load at the current scale would be a lot. Internal on-boarding can be a lot.

Ensuring the contributions are of good quality.

Project management would expose issues within the program and would not allow the internal team to be as frank as they would like. They work in person meetings so they can cut down on documentation.

. How many people on your team have prior experience with open source development?
. Do you have an upstream and/or user community?


== Project management

This section helps us understand how each team manages their project work and what methods/practices they use.

. Do you use a project management method like waterfall or agile?

Kanban for software dev. The rest of their project is on monday.com

. Do you hold daily or weekly meetings to track progress with the core development team?

Scheduled fortnightly meeting for cleaning the backlog as well as a demo.

. Are these meetings or meeting notes recorded anywhere?

No. Outcomes are usually recorded on github through new issues or detailing existing issues, points, etc.

. What tools do you currently use for project management (e.g. Trello)?

Github.

== Testing / code health

This section helps us understand how each team is writing code and if they are in a habit of writing tests for their code.
Writing tests is important because this supports other ways to grow a community of people around the project later.
Tests enable others to make small changes to a project and feel confident that their change works as expected before they submit a contribution.
It also supports using other tools like continuous integration or test gating.

. Do core developers regularly write unit or functional tests?

There are functional and unit tests. Not every PR has unit tests against it but there are areas of testing.

. About what percentage of your code base is tested?

20%

. What testing framework is used?

jist and mockr

. Do you use any code health checking tools in your current workflow?

Linting, style guide.

. Did you receive peer reviews on your code base in the last three months by someone outside of your organization?

Only internally. 

. Do you use any automation tools to deploy your project? (e.g. Ansible, Chef, Docker containers, etc.)

Yes, code ship runs the tests on the PR and deploys through github hooks.

== Documentation

This section helps us understand the documentation culture within each cohort.
Some teams may do this better than others, and these questions help us evaluate where each team is in terms of writing great documentation.

. Do all open source repositories have a README with an explanation of what the project does and why?

The readme explains how to get set up and running. 

. Do any projects have a written, documented guide that explain how to create a development environment?

See above.


== Miscellaneous

This can be any questions we think are worth asking but don't fit into another category.

. What would need to happen for you to focus more on improving the transparency and open source community of your project?

The main reason is capacity. They would need a community manager type of position. Focus on managing the community aspect and publicizing.

Additional internal resources to work with reviewing and testing external contributions.

Consulting expertise.

. What does success look like in a world where you have released your project as open source?

Interested in people forking project for their own uses. Less about contributions.


Open source can feel risky and open up the organization for blow-back. Algorithms that present data can have a bug and it can end up looking bad. They want people to trust the data and not reading it.

For example a project partner got in contact because the chart was wrong. You don't want these conversations to play out in public.