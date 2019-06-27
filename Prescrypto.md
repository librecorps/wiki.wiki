# Overview
Location: Mexico
> Prescrypto is building RexChain, a healthcare blockchain designed to guarantee portability of sensitive clinical data in a secure and private way. RexChain shifts data ownership to users, empowering them to decide how, and with whom they want to share their information.

# Initial Call Notes



### Current Situation
This team is in an excellent position. They have so much done already, they probably don't need much from us.
They have been thinking about and integrating open source development practice into their workflow for a over a year now. The product is already deployed, Everardo reports that they're reaching 6000 new patients each month, 8500 prescription are processed each month through about 1200 doctors.

You can find their public repo for their blockchain tech here: [RexChain](https://github.com/Prescrypto/RexChain)

It has already been forked for another project by someone external to the company, I didn't get a project name, but it's a similar concept, but with genetics.

The blockchain tech is all open source, but the UI and app for the doctors and patients using the service are proprietary. 

### Testing
- Unit tests started being written a month ago, covering the most essential functions as of right now, by Everardo estimation they have 5 percent of the code based covered by unit tests.
- Automation tools are already deployed, they're using a tool (didn't get the name) to send the code to an external server to test the code.
- Health Tools are being used already, specifically [Flake8](http://flake8.pycqa.org/en/latest/) for coding standards and [Bandit](https://pypi.org/project/bandit/) for security.
- They're using a pull request workflow already and every pull request mandates a code review by someone else, so they also have peer reviews integrated this way.
   
### Project Management
- Adhere strictly to the SCRUM methodology.
- Biweeklies, sprint reviews, assigning tasks, and daily standups.
- Record the calls, put them all on a public Google Drive folder. (do not currently have a link)
- Use [Scrum Poker](https://scrumpoker.online) to gauge the difficulty of a task and grade the team members on a task.
- Use [Trello](https://trello.com/) to handle their epics, sprints, and individual task management.

### Documentation
As you can see in the [repo](https://github.com/Prescrypto/RexChain ) they have a comprehensive Readme with development environment setup, mission statement, and some technical explanation. It's an A+ Readme. 

Additionally they have a [wiki](https://github.com/Prescrypto/RexChain/wiki/Bandit) going into a few more technical details that aren't described in the Readme.


#### Existing Community
Originally the project was downstreamed from [NaiveChain](https://github.com/lhartikk/naivechain) but have since removed the tech and started over from scratch.
 However, they currently have a downstream project, [This](https://github.com/GuguNewman/RexChain) though it doesn't look like it's been active recently, Everardo said that the concept was to use the blockchain to handle genetic information.


##Overall
This team is in a very good spot. Everything from the testing, documentation, and development look like they're in full gear.