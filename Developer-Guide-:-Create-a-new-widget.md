## Preamble : 

For start, I recommend "forking" the repository to easily deploy dashingJs with wigets on your server. Otherwise, it is also possible to create your repository only with your widget to deploy it manually on your server.

DashingJs is a application developed with angularjs. For create a new widget, 
it is best to work in "dev mode". The "dev mode" provides more practical tools (gulp, karma, nodejs, jasmin, auto refresh, sass, the builder ...). I also recommend working on an adapted workstation (not the raspberry) to take advantage of the many tools offered by the "dev mode".

To work in "dev mode", it is recommended to use an IDE that supports **Gulp**.

Once your fork of dashingJs locally, be sure to run a **npm install** in your dashingJs folder.

You'll need to configure a php server (apache, nginx ...) with php fpm which will be set to http://localhost:80 is the root folder of dashingJs.

Exemple of nginx configuration : 

**nginx/sites-enabled/default.conf**

```
server {
    listen 80;
    listen [::]:80;

    root /my/path/of/dashingJs;
    index index.php;

    location / {
        add_header 'Access-Control-Allow-Origin' '*';
        add_header 'Access-Control-Allow-Credentials' 'true';
        add_header 'Access-Control-Allow-Methods' 'GET';
        try_files $uri $uri/ =404;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/var/run/php5-fpm.sock;
    }
}
```

## Required : 

 - [npm](https://www.npmjs.com/) >= **3.10.9**
 - [nodejs](https://nodejs.org/en/) >= **6.9.1**
 - [bower](https://bower.io/) >= **1.8.0**

## Step 1 : The widget name

Choose widget name that is not already used. The widget must always have a unique name. 
The ideal would be to prefix the name of your widgets with a name that represents you.

Exemple : **mg_myAwesomeWidget** , **mg_myAwesomeOtherWidget**

## Step 2 : The widget files

To create your widget, you need to add your widget folder in `app/widgets`.

Exemple : **app/widgets/mg_myAwesomeWidget**

In this folder, you must have minimum 3 files (the indispenssables).

- widget.scss
- widget.js
- widget.html

These files are automatically loaded if the widget is called.

## Step 3 : The layout

You can put the css class and controller name you want, but I recommend you keep this nomenclature: dashingJs{WidgetName} and dashingJs{WidgetName}Ctrl 

Simple Exemple : app/widgets/mg_myAwesomeWidget/widget.html

```html
<div class="dashingJsMgMyAwesomeWidget" ng-controller="dashingJsMgMyAwesomeWidgetCtrl">
    <p>{{message}}</p>
</div>
```

## Step 4 : The controller

Simple Exemple : app/widgets/mg_myAwesomeWidget/widget.js

```javascript
'use strict';

angular.module('dashingApp.dashboard').
controller('dashingJsMgMyAwesomeWidgetCtrl', function($scope) {
    $scope.message = $scope.item.params.message || 'Hello World';
});
```

## Step 5 : The style

The CSS is pre processed with [Sass](http://sass-lang.com/). 

Simple Exemple : app/widgets/mg_myAwesomeWidget/widget.scss

```sass
.dashingJsMgMyAwesomeWidget{
  > p {
    color: #fff;
    font-size:30px;
    margin-top: 150px;
  }
}
```

## Step 6 : The configurations

Add your widget in your config file.

Exemple app/config.js

```javascript

var config = {
    [...]
    items: [
        {
            sizeX: 1,
            sizeY: 1,
            row: 0,
            col: 0,
            background: '#686377',
            icon: null,
            widget: 'mg_myAwesomeWidget',
            params: {
                message: 'Slytherin is the best !'
            }
        },
        [...]
    }
}
```

## Step 7 : Test your widget in live

Run gulp serve. This will launch the compilation of DashingJs, the nodejs development server and open the application in your browser at http://localhost:9001.

## Step 8 : You ready ? Build DashingJS App with Gulp !

soon...

## Step 9 : Your widget is Awesome ? Share it !

soon...

## Need help ? 

I will be happy to help you realize your widget, so do not hesitate... [contact me](https://github.com/MikhaelGerbet) ;)