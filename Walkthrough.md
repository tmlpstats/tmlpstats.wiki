# Code Walkthrough

We're going to go through how to navigate the structure of the TMLP stats application and then a walkthrough of how to find common things in the application.

 * [Basic Overview](#basic-overview)
 * [Example 1 - Global Report](#example-1---global-report)
 * [Example 2 - Local Report](#example-2---local-report)

## Basic overview

The tmlpstats web application is written in PHP using the [Laravel](http://laravel.com/) framework. Laravel is a MVC framework in its design and the layout of the files feels a lot more like application frameworks in other languages such as Ruby on Rails or Django than more "traditional" PHP where each action is directly sent to some `.php` file.

### Folder Layout
All of the important code is within the `src/` folder of the tmlpstats repo; and the majority of the actual "meat" of the application is furthermore inside `src/app/`

**Primary folders**

These are the ones you will most be working with to work on the application

|Folder|Purpose|
|------|-------|
|`src/app`|[Models](#models)|
|`src/app/Http`|[HTTP Application](#http)|
|`src/app/Http/Controllers`|[Controllers](#HTTP-Controllers)|
|`src/app/Reports`|[Reports Support](#reports)|
|`src/resources/views`|[Views](#Views)|
|`src/tests/unit`|[Tests](#Tests)|
|`src/resources/assets/js`|[JS/React Frontend](#frontend)|

**Less important folders**

|Folder|Purpose|Additional notes|
|------|-------|----------------|
|`src/app/Http/Middleware`|[Middleware](#HTTP-Middleware)|utility code to provide additional functionality to controllers|
|`src/config`|[Configuration](#configuration)|Configuration helps set up the application, mostly you don't need to edit it|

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

#### Frontend

Our application is moving more and more towards a javascript based frontend using React. Some reasons for this include:
 * Provide better interactivity as a 'single page app' (think Facebook, gmail) with a lot of client-side power.
 * Design reusable 'components' that provide functionality of use to us
 * Better options for doing ARIA (accessible rich applications) due to componentization

We will update this in June 2017 to talk more about this part of the architecture


## Example 1 - Global Report

Sorry, this is completely out of date in 2017. We will move this into the codebase soon to make it follow the commits better.

**Phase 1: initial request**

1. You make a request to `http://tmlpstats.com/globalreports/10` to get a global report. The route in [`app/Http/routes.php`][routes-global-report] says the controller to handle this is called `GlobalReportController`.

2. [`app/Http/Controllers/GlobalReportController.php`][global-report__show] is fired up, and the [`show`][global-report__show] method is called. This method checks you have authorization to perform the action, and then renders a blade template.

3. [`resources/views/globalreports/show.blade.php`][global-report-show-blade] is rendered using the blade template functionality to display your global 1

**Phase 2: showing report tab**

1. The page now comes up, and the first viewed item is the ratings summary tab. This triggers a new request under the hood via AJAX: `/globalreports/<id>/ratingsummary`

2. This hits the [`dispatchReport`][dispatch-abstract__dispatchReport] method which is actually in the controller's base class [`ReportDispatchAbstractController`][dispatch-abstract__dispatchReport]. 

3. This now dispatches actions via the [`runDispatcher`][GlobalReport__runDispatcher] method: 

4. The runDispatcher now calls [getRatingSummary][GlobalReport__getRatingSummary] which loads some data and prepares it for presentation.

5. It enlists the help of the [`app/Reports/Arrangements/RegionByRating`][RegionByRating] [arrangement](#Reports-Arrangements) to format the data for presentation

6. It now renders via template [`ratingsummary.blade.php`][view_ratingsummary]

[routes-global-report]: https://github.com/pdarg/tmlpstats/blob/master/src/app/Http/routes.php#L35
[global-report__show]: https://github.com/pdarg/tmlpstats/blob/master/src/app/Http/Controllers/GlobalReportController.php#L80
[GlobalReport__runDispatcher]: https://github.com/pdarg/tmlpstats/blob/master/src/app/Http/Controllers/GlobalReportController.php#L180
[GlobalReport__getRatingSummary]: https://github.com/pdarg/tmlpstats/blob/master/src/app/Http/Controllers/GlobalReportController.php#L239
[global-report-show-blade]: https://github.com/pdarg/tmlpstats/blob/master/src/resources/views/globalreports/show.blade.php
[dispatch-abstract__dispatchReport]: 
https://github.com/pdarg/tmlpstats/blob/master/src/app/Http/Controllers/ReportDispatchAbstractController.php#L80
[RegionByRating]: https://github.com/pdarg/tmlpstats/blob/master/src/app/Reports/Arrangements/RegionByRating.php#L180
[view_ratingsummary]: https://github.com/pdarg/tmlpstats/blob/master/src/resources/views/globalreports/details/ratingsummary.blade.php

## Example 2 - Local Report

TODO
