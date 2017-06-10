Welcome to the MoneyLake.Api wiki!

## Main features of the project

- An admin should be able to manage logins (send invitation and delete users)
- A login can be a combination of email + password (optional: facebook / google account, can use auth0.com integration)
- An admin should be able to see all works in a greenhouse for a certain period
- A user should be able to log his work like "doing `operation` in greenhouse number `N`, it tool `Z` hours on a certain `date`.

## Technology stack

* **Backend:** .NET Core
* **Frontend:** React + Webpack
* **Database:** MS SQL / Postgres / ? (limited by database provider)
* **Hosting:** (investigate) AWS / Azure / ?
* **CI:** Trevis / TeamCity (https://travis-ci.org/)
* **DI:** (investigate) Octopus?
* **CMS** (for translations) - (investigate) https://www.contentful.com/ or https://piranhacms.org/
* **Logs** (ELK? Elastic search + Logstash + Kibana)



