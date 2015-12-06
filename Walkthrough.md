# Code Walkthrough

We're going to go through how to navigate the structure of the TMLP stats application and then a walkthrough of how to find common things in the application.

## Basic overview

The tmlpstats web application is written in PHP using the Laravel(http://laravel.com/) framework. Laravel is a MVC framework in its design and the layout of the files feels a lot more like application frameworks in other languages such as Ruby on Rails or Django than more "traditional" PHP where each action is directly sent to some `.php` file.


### Folder Layout
All of the important code is within the `src/` folder of the tmlpstats repo; and the majority of the actual "meat" of the application is furthermore inside `src/app/`

**Primary folders**

These are the ones you will most be working with to work on the application

|Folder|Purpose|Additional notes|
|------|-------|----------------|
|`src/app`|[Models](#models)|Define database tables|
|`src/app/Http`|[HTTP Application](#http)|Everything for handling web requests.|
|`src/app/Http/Controllers`|[Controllers](#HTTP-Controllers)|Web requests go to actions here|
|`src/app/Reports`|[Reports Support](#reports)|Definitions and support code for building reports|
|`src/resources/views`|[Views](#Views)|Templates for how to render a page|
|`src/tests/unit`|[Tests](#Tests)|Unit tests|

**Less important folders**

|Folder|Purpose|Additional notes|
|------|-------|----------------|
|`src/app/Http/Middleware`|[Middleware](#HTTP-Middleware)|utility code to provide additional functionality to controllers|
|`src/config`|[Configuration](#configuration)|Configuration helps set up the application, mostly you don't need to edit it|
TODO

#### Models

Models are classes, each of which represent a database table. You use models to interact with the database from other parts of application code.

#### HTTP

The HTTP folder is where the primary code lives which deals with requests coming in from the web.

<a name="HTTP-Controllers"></a>
**Controllers**

A controller is the primary entry point for web requests to the application. More on this soon.

#### Views

Views are written as [Blade Templates](http://laravel.com/docs/4.2/templates#blade-templating) which is a templating format that adds helpful directives for rendering, also features like block inheritance, combined with still being able to go into PHP-mode to do PHP-esque things.

#### Reports

The reports folder has the reporting framework code. more on this soon.
