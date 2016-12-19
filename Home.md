The project uses an older version of [MEAN.JS](https://meanjs.org/) as its framework.

We use Angular.js version one, and the control panel uses the [AdminLTE](https://almsaeedstudio.com/) framework. The application is designed to be deployed to [Heroku.com](http://www.heroku.com), using the heroku addons [mLab](http://www.mLab.com) for database storage and [SendGrid](http://www.sendgrid.com) for e-mail delivery. The Google Maps API is used to assign drivers to delivery routes.

We use Grunt to automate build tasks, passport.js for authentication, mongoose, and Karma for unit-testing.

The directory `/app` contains server side code.  
The directory `/config` contains configuration code loaded during startup, including the express initialization.  
The directory `/public` contains client side code, and is viewable by the user.

The main view is contained in the file `app/views/layout.server.view.html`. This file contains the wrapper code

```
  <div class="wrapper">
    <!-- Header, contains the logo -->
    <header class="main-header" data-ui-view="header"></header>
    <!-- Sidebar, contains the sidebar navigation -->
    <aside class="main-sidebar" data-ui-view="sidebar"></aside>
    <!-- Content, contains the page content-->
          <div class="content-wrapper" data-ui-view="content"></div>
          <!-- Footer -->
    <footer class="main-footer" data-ui-view="footer"></footer>
  </div>
```

When the client receives the page, the four elements `main-header`, `main-sidebar`, `content-wrapper`, and `main-footer` are initially empty. The Angular router populates them with appropriate content based on the client's url string. For the root direct `/` (e.g. www.food-bank-app.com/), the content is determined by the core module.