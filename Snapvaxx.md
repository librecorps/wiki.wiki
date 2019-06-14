# Product Overview

From the needs assessment:

> Currently, the magnitude and causes of vaccination gaps is not assessed efficiently enough or on a real
time basis and is further compounded by the quality of data from offline field processes, leading to
ineffective use of data to enable informed health systems interventions required to improve vaccination
coverage, timeliness, equity &amp; continuity of care.

> Current operational process: Currently, the MCP card is filled out by the ANM’s at the point of service
usually, the local Village Health and Nutrition Day VHND, but the entry of immunization data occurs
offline, at the Primary Health Centre PHC, with delays. There are also many problems related to the
incompleteness of MCTS data (Mother &amp; Child tracking system), poor data quality, delayed data entry,
resulting in a poor overall fit to operational goals such as use of the data for session planning &amp;
monitoring, and beneficiary reminder messaging as well. (Gera et al., 2015 and Natarajan et. Al, 2017)

> The plan is to develop an application for optical scanning of the Mother and child protection
card immunization record for use by frontline workers equipped with a mobile smartphone. Real time
point of service data entry will leapfrog the existing MCTS/RCH approach based on data entry at the
Primary Health Center (PHC) to improve data accuracy, timeliness and completeness. Improved data
will help reduce supply chain challenges, last mile immunization process planning &amp; program
implementation, beneficiary communication (reminders) &amp; engagement (feedback) using a voice (IVR)
based communication platform (Mobile Vaani) and effectively offer a powerful approach to monitoring
and performance assessment.

Looks like they are planning on using Biometrics along with IVR and internet enabled tools to create a more efficient tracking system and selling it as a platform.

# Intro Call

## Current situation

This section helps us understand where each team is at the moment.

- What is your product elevator pitch? (i.e. describe project in 2-3 sentences)

Company mean's the voice of the village. Provide their community radio station technology and engagement to NGOs. Pivoted into mobile platform in 2013. Their product is essentially a normal radio station but over IVR. Can interact with the radio using basic IVR technology.

Eventually it turned into a social media over IVR. Targets undeserved populations and distributed information on health, governance, etc. Partner with major indian organizations to deploy platform for specific use cases.

- What milestones are you currently working towards?

Newest customer is this healthcare and vaccination sector. Working to get workers to switch from paper based systems to what we have now.

   - High level - rule out the MVP be end of June, test it until the end of November. Release end of January
   - Low level - set up optical scanning stack to scan all of the paperwork, then build in IVR integration.

- How much of your project is currently open source?

   - Not open source - still working on how to open source. Use open source libraries.

- If you could grade how well your team does open source, what grade would you give yourself and why?

- Any open source challenges that are already on your mind?

   - Packaging and releasing the product.
   - Shipping the ML model and retraining the model.
   - Open sourcing and business strategy on how to productize existing system and working with the .

- How many people on your team have prior experience with open source development?

   - not exactly

- Do you have an upstream and/or user community?

   - no. machine learning models come from forks.


== Project management

This section helps us understand how each team manages their project work and what methods/practices they use.

- Do you use a project management method like waterfall or agile?

Agile, weekly, bi-weekly scrum meetings

- Do you hold daily or weekly meetings to track progress with the core development team?

yes. 

- Are these meetings or meeting notes recorded anywhere?

Meeting minutes are sometimes taken and shared

- What tools do you currently use for project management (e.g. Trello)?

gitlab and trello


## Testing / code health

This section helps us understand how each team is writing code and if they are in a habit of writing tests for their code.
Writing tests is important because this supports other ways to grow a community of people around the project later.
Tests enable others to make small changes to a project and feel confident that their change works as expected before they submit a contribution.
It also supports using other tools like continuous integration or test gating.

- Do core developers regularly write unit or functional tests?

Focusing on MVP now and then testing will be integrated

- About what percentage of your code base is tested?
- What testing framework is used?
- Do you use any code health checking tools in your current workflow?

Some developers do but it's not a protocol

- Did you receive peer reviews on your code base in the last three months by someone outside of your organization?

All branches that are merged into master for code review

- Do you use any automation tools to deploy your project? (e.g. Ansible, Chef, Docker containers, etc.)

deployment is a variety of bash commands

## Documentation

This section helps us understand the documentation culture within each cohort.
Some teams may do this better than others, and these questions help us evaluate where each team is in terms of writing great documentation.

- Do all open source repositories have a README with an explanation of what the project does and why?

Marketing material is written explaining what the project does and etc. not open source.

- Do any projects have a written, documented guide that explain how to create a development environment?

Has a README.md.

## Miscellaneous

This can be any questions we think are worth asking but don't fit into another category.

- What would need to happen for you to focus more on improving the transparency and open source community of your project?

Firstly, we need to understand how the whole open source model works and how it can integrate into the business model. 

Secondly, we need people who have more expertise in running open source projects and do community management and software architecture in a more open source way.

- What does success look like in a world where you have released your project as open source?

We want the product to scale to be quite large. Open sourcing seems integral in being able to achieve that scale because there's a larger community out there that should be able to help achieve that scale.


They're very interested in working with the DHIS2 system. We should look into who we can connect them to as they're wanting to integrate at a very early stage.