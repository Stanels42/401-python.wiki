# Deployment
To be able to deploy with there are some changes that need to be made so the site can run on a server. First is splitting the settings into local and development. Some changes as to who can host need to be made but will break the test server. On top of that some variables should to be moved into their own .env file to keep them private to the server.

# IaaS vs PaaS
These two pages really just give us context to how we've been handling the servers this week. First there is as a service that is where you serve pages to the client to have their browser render them. And the other as a platform is where you serve an API instead that can be used to display instead.