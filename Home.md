The project uses an older version of [MEAN.JS](https://meanjs.org/) as its framework.

We use Angular.js version one, and the control panel uses the [AdminLTE](https://almsaeedstudio.com/) framework. The application is designed to be deployed to [Heroku.com](http://www.heroku.com), using the heroku addons [mLab](http://www.mLab.com) for database storage and [SendGrid](http://www.sendgrid.com) for e-mail delivery. The Google Maps API is used to assign drivers to delivery routes.

We use Grunt to automate build tasks, passport.js for authentication, mongoose, and Karma for unit-testing.

The directory `/app` contains [server side code].  
The directory `/config` contains configuration code loaded during startup, including the express initialization.  
The directory `/public` contains [client side code], and is viewable by the user.
