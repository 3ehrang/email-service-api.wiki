![Bifrsot Micro-Service](https://github.com/3ehrang/email-service-api/blob/master/public/images/Mail%20Microservice%20Bifrost.png)
## Assumption:

I assumed that there is an API gateway as a single entry point in front of the micro-service, which is responsible for authentication.

## About Choices:

### 1. Worst-case scenario if all email services failed.
    
* There is two level
    * **_Level one:_** Fire an operation-failed event, which could send notification via different log channel like slack … to notify about service unreachable situation.
    * _**Level two:**_ If for any reason level one failed there is another option, for now it is empty but it could be sending to another micro-service to notify about the problem.


### 2. Why Laravel?
* Choosing Laravel was not the best choose, just good chose because I‘ve worked with Laravel enough to finish the challenge in proper time so that was not a technical decision.
* Lumen is a lighter and faster version of Laravel and could be good choice either.
### 3. About email gateway package
* I developed an independent package called email gateway to separate third party email sending platforms from the system, it could include as a repository dependency, for instance if we want to change this microservice core or structure it would be a great help.
* I used adapter design pattern to make it easy add a new mail platform in this package
* Package link: [Github](https://github.com/3ehrang/email-gateway) [Packagegist](https://packagist.org/packages/beno/email-gateway)
### 4. Queue implementation
* I crafted two queues, one for saving incoming emails in database and the another for sending emails, both designed in Laravel queue.
* I used Laravel queue as a stable and reliable queue that has a nice dashboard (Horizon) allows us easily monitor both queues in one approach.
* I wish if I had time to implement saving queue in Laravel and sending queue in RabbitMQ. 
### 5. How emails handler’s been implemented
* I designed chain of responsibility pattern to handle each email’s platform if one handler fails next one tries to send email and this will continue up to the end.
* Each handler has a configuration which is defined in gateways configuration file.
* Email handler calls handlers by defined priority in gateways configuration file.
### 6. VueJS application
* This application uses same endpoints for sending and getting emails for monolithic reasons.
### 7. Service and Repository
* Using this technique and pattern make us able to separate the system logic from coding for instance if we want to migrate from Laravel to Lumen.
* Also each service is responsible for closely related function and repository via dependency injection..
### 8. What is Service ID (sid)
* Creating unique ID for each request to tie the request, database and log together and able us easy track each request from beginning to the end and return into response for following up.
### 9. Response in JSend format
* System used simple JSend response format for unification and testing purpose.
### 10. Log
* I added a log formatter in order to unify all logs format but I desire to add a log service to handle all logs.
### 11. What is Bifrost :)
* I just called the whole system with this name Bifrost cause it’s like a bridge connecting applications with email services. For more information take a look at this [https://en.wikipedia.org/wiki/Bifr%C3%B6st](https://en.wikipedia.org/wiki/Bifr%C3%B6st)
## Improvements:
**1.** Release all separated part like services as a Laravel dependent package to make micro-service uses these package as its own dependencies.

**2.** Perform a load and performance testing to make sure about the architecture and fix probable issues.

**3.** Inserting a mechanism to put off each email service if not abled to send emails after n times of retries then send a notification to administrator or slack channel about the problem.

**4.** Considering limitation per months or year for each email service sending.

**5.** Using RabbitMQ as a queue handler for sending emails and Laravel queue for saving emails.

**6.** Adding VueJS pagination for emails list.

**7.** Creating a log service to handle all logs and sending them to a centralized log service like Kibana.

