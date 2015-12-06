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
|`src/app`|[Models](#Models)|Define database tables|
|`src/app/Http`|[HTTP Application](#HTTP)|Everything to do with handling web requests.|
|`src/app/Http/Controllers`|[Controllers](#HTTP-Controllers)|Web requests hit a controller first and perform an action|
|`src/app/Reports`|[Reports Support](#Reports)|Definitions and support code for building reports|
|`src/resources/views`|[Views](#Views)|Templates for how to render a page|
|`src/tests/unit`|[Tests](#Tests)|Unit tests|

**Less important folders**

|Folder|Purpose|Additional notes|
|------|-------|----------------|
|`src/app/Http/Middleware`|[Middleware](#HTTP-Middleware)|utility code to provide additional functionality to controllers|
|`src/config`|[Configuration](#Configuration)|Configuration helps set up the application, mostly you don't need to edit it|
TODO

#### Models

Models are blah de blah de blah

#### HTTP

HTTP is Blah de Blah blah blah blah

<a name="HTTP-Controllers"></a>
**Controllers**

A controller is a something something something