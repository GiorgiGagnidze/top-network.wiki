We will use [PaaS](https://en.wikipedia.org/wiki/Platform_as_a_service) and [DBaaS](https://en.wikipedia.org/wiki/Cloud_database) cloud services not to spend too much resources in deployment and maintenance. These kind of services are very handy for startups and MVPs. We will save money for DevOPs and DBAs. All of them have very user-friendly dashboards, scaling just by clicking one button, free plans - this means that application can be launched without spending a penny.
Price estimations below heavily depends on the actual application traffic.

## Heroku
Node.js and React applications will be hosted on [Heroku](https://www.heroku.com). Heroku has built-in [CI/CD](https://en.wikipedia.org/wiki/CI/CD) pipeline and auto scaling. It can automatically scale allocated resources up-to your limit if the website is having higher traffic than usual.  
* For the MVP we will need one Standard 1x dyno which will cost 25$ + 10$ for CI support per month.  
* For one million users after horizontally and vertically scaling our dynos we will need to spend around 500$ per month for Heroku. We will try multiple combinations of different dyno sizings and choose the best one. For example all combinations below cost 500$: 
1. 5 x (Standard 2x) + (Performance M)
1. (Performance L)
1. 10 x (Standard 1x)

![heroku_dyno_pricing](https://i.imgur.com/5A3YzSr.png)
  
## MongoDB
We will use [MongoDB atlas](https://www.mongodb.com/cloud/atlas) to host MongoDB database.
* MVP atlas will be free. 
* For one million users it will cost around 570$ per month. We will choose GCP as cloud service provider, us-east1 as a region, 7,5 GB RAM and 370 GB storage.  
On average, let’s assume we need to have around 250 posts in every user’s feed that we want to keep in memory for a quick fetch. Let’s also assume that on average each post would be 1KB in size. This would mean that we need to store roughly 250KB of data per user. To store all this data for all 1m users we would need around 250GB of memory.  
120GB(270 - 250) will be left to store all the MongoDB 'collections' and 'documents' which is more than enough for 1m users.

![atlas_pricing](https://i.imgur.com/zdo6x6Y.png)
  
## AWS S3
* [AWS S3](https://aws.amazon.com/s3) will be completely free on day one.  
* For one million users if we estimate monthly image/video transfer to 30000 GB and total storage to 10 TB monthly pricing should be around 2900$.
* Transfer pricing  
![transfer_pricing](https://i.imgur.com/1MrIU9s.png)
* Storage pricing  
![storage_pricing](https://i.imgur.com/p7Uc4Na.png)
  
## Mobile application publishing costs
* [Mobile application publishing costs](https://www.quora.com/How-much-does-it-cost-to-publish-a-mobile-app)  
* App Store - 99 $/year  
* Play Store - 25 $ one time fee