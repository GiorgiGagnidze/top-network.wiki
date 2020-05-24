We will use [PaaS](https://en.wikipedia.org/wiki/Platform_as_a_service) and [DBaaS](https://en.wikipedia.org/wiki/Cloud_database) cloud services not to spend too much resources in deployment and maintenance. These kind of services are very handy for startups and MVPs. We will save money for DevOPs and DBAs. All of them have very user-friendly dashboards, scaling just by clicking one button, free plans - this means that application can be launched without spending a penny.
Price estimations below heavily depends on the actual application traffic.

## Heroku
Node.js and React applications will be hosted on [Heroku](https://www.heroku.com). Heroku has built-in [CI/CD](https://en.wikipedia.org/wiki/CI/CD) pipeline and auto scaling. It can automatically scale allocated resources up-to your limit if the website is having higher traffic than usual.  
* For the MVP we will need one Standard 1x dyno which will cost 25$ + 10$ for CI support per month.  
* For one million users after horizontally and vertically scaling our dynos we will need to spend around 500$ per month for Heroku.

![heroku_dyno_pricing](https://i.imgur.com/5A3YzSr.png)

## MongoDB
We will use [MongoDB atlas](https://www.mongodb.com/cloud/atlas) to host MongoDB database.
* MVP atlas pricing will be around 10$ per month. 
* For one million users it will cost around 570$ per month.

![atlas_pricing](https://i.imgur.com/zdo6x6Y.png)

## AWS S3
* [AWS S3](https://aws.amazon.com/s3) will be completely free on day one.  
* For one million users if we estimate monthly image/video transfer to 30000 GB and total storage to 10 TB monthly pricing should be around 3000$.
* Transfer pricing  
![transfer_pricing](https://i.imgur.com/1MrIU9s.png)
* Storage pricing  
![storage_pricing](https://i.imgur.com/p7Uc4Na.png)

## Mobile application publishing costs
* [Mobile application publishing costs](https://www.quora.com/How-much-does-it-cost-to-publish-a-mobile-app)  
* App Store - 99 $/year  
* Play Store - 25 $ one time fee


[WITH THE IMAGES ITS HARD TO CLEARLY SEE THE PRICING COMPONENTS CAN YOU CLEARLY BULLET POINT THE PRICES AND THE IMAGES CAN ACT AS SUPPORT.

* DESCRIPTION                                 COMPANY   PRICE 
* Host Server  (Node.JS and React) 1 x dyno   Heroku   $35 USD per month
* xxx xxx 
* xxx
* xxx
* xxx]