#### Backend

![](http://i.imgur.com/ZpYn8XO.png)

##### Frontend

The Angular client follows this directory structure:

```
app/
----- shared/   // acts as reusable components or partials of our site
----- components/   // each component is treated as a mini Angular app
---------- home/
--------------- homeController.js
--------------- homeService.js
--------------- homeView.html
---------- blog/
--------------- blogController.js
--------------- blogService.js
--------------- blogView.html
----- app.module.js
----- app.routes.js
assets/
----- img/      // Images and icons for your app
----- css/      // All styles and style related files (SCSS or LESS files)
----- js/       // JavaScript files written for your app that are not for angular
index.html
```
