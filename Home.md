#What is APISeed Project

The APISeed project attempts to serve as a starting point for new API projects.  I'm using all of my favorite technologies that I rarely ship an app without.  The key features include:
 - [Database/Application code synchronization](https://github.com/lreading/APISeed/wiki/DataLayer)
 - Separation of responsibilities
 - [Repository pattern for Data Layer using Dapper dot Net](https://github.com/lreading/APISeed/wiki/DataLayer)
 - Identity Framework Integration
 - Role based authorization
 - Error Pages
 - Async account emailing functionality
 - MVC / WebAPI authentication (token & cookie)
 - [Logging (log4net and ELMAH)](https://github.com/lreading/APISeed/wiki/Logging)

____
#Configuration / Use

To use this project, clone it and copy it to where you want.  It may be a pain to change the assembly names and whatnot, and I plan to see if I can make this a template in the future.

A few changes in the web.config file, and you should be up and running!  See [configuration](https://github.com/lreading/APISeed/wiki/Configuration)

____
#Project Structure
 - [DataLayer](https://github.com/lreading/APISeed/wiki/DataLayer)
 - [Domain](https://github.com/lreading/APISeed/wiki/Domain)
 - [Web](https://github.com/lreading/APISeed/wiki/Web)
 - [Tests](https://github.com/lreading/APISeed/wiki/Tests)
 - [Business Layer](https://github.com/lreading/APISeed/wiki/Business-Layer)

____
#Credits
The following packages/tools are used:
 - [FluentAssertions](http://www.fluentassertions.com/)
 - [Dapper Dot Net](https://github.com/StackExchange/dapper-dot-net)

Credit to Bradley Braithwaite for his excellent article on the [Dapper Repository Pattern](http://www.bradoncode.com/blog/2013/05/orms-don-reinvent-wheel.html)