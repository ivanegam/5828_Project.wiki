# Project overview

## What is your project all about? What are you trying to achieve?
The core goal of our project is to compile information relating to the ongoing COVID-19 pandemic and vaccination effort. This includes showing objective metrics including daily case and vaccination counts in the United States, as well as subjective metrics about the human perception of the current situation in the Denver–Boulder–Colorado Springs–Fort Collins area. The latter is covered by counting tweets with COVID-19- and vaccine-related terms ("covid" and "vaccine"), and by analyzing tweet data to retrieve hashtags most frequently associated with tweets containing these terms. Additionally, a sentiment analysis using [AFINN-165 (list of English words rated for valence)](https://github.com/words/afinn-165) is performed on the tweet contents.

## What technologies are you using?
- **Project planning:** Trello
- **Language:** Elixir
- **Build tool:** Mix
- **Testing:** ExUnit
- **Frameworks:** Phoenix
- **Data persistence:** Ecto, PostgreSQL
- **Messaging:** Phoenix
- **Production:** Heroku
- **Continuous integration:** GitHub and Heroku
- **Monitoring:** Phoenix's LiveDashboard
- **Continuous delivery:** GitHub and Heroku

## How are you deploying your system?
We are deploying our system to Heroku.

## What design decisions have you made?
- [Stack and technologies](#what-technologies-are-you-using)
- Pipeline (see below)

<img src="https://github.com/ivanegam/5828_Project/blob/main/pipeline.svg" alt="Project pipeline" width="800"/>

## What processes are you using to coordinate your team?
- Slack for communication
- Trello for user stories, epics/labels, and tasks
- Google Sheets for burndown charts
- Weekly Zoom meeting for project coordination

## How is work distributed across the team? Who is doing what for each iteration?
- We have a weekly rotation for the essays (Stephane, Ivane, Derek, Dalton)
- During weekly Zoom meetings, we allocate tasks evenly between team members, ensuring each person takes on a mix of designing, coding, and writing