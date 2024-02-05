# Development Guidelines

## Git

### Workflow

We are using the Gitflow as our Git Workflow. It is described below

> This workflow employs two parallel long-running branches:
>
> * **master**
>   * used for releases only
> * **staging**
>   * created from `master`, this is the home of all completed and stable features prepared for the next release. It will be hosted on the server.
> * **dev**
>   * created from `staging`. This branch stores fresh completed features, which are ready to be tested live in the `staging`.
>
> When you start working on a new feature, create a new `feature` branch from `dev`. Create as many feature branches in parallel as you want and need. When the work is done and the feature is tested, merge the code back to `dev`.
>
> \-- https://buddy.works/blog/5-types-of-git-workflows#gitflow

If the whole team wants to merge the `dev` branch into the `staging` branch and everything on the `dev` branch works perfectly. We will not use any release branch on the link above.

Git Commit Messages should be meaningful and details about them are shown in the next section.

For our Mockups we use a branch called `mockup` which is coming from `dev` and will be merged into `dev` after the MR1 for the further implementation.

### Commit Messages

Every Git Message starts with its type <span dir="">(feat, fix, refactor, test, style, docs)</span>. After that there will be the # and the ticket number referring to the issue followed by a message specifying what has changed.

For example:

* feat #3: add ... button, feat #5: add ... class, feat #7: add ... component
* fix #2: button ... does not react to click, fix #4: function foo() throws Exception on Invalid Input
* refactor #6: changed name in ... class from ... to ...
* test #7: added test ... , test #8: removed test ... , test #12: adapted test ... to ...
* style #10: changed margin in ... html/css
* docs #3: added docs to ... class

## Development process

1. A ticket will be created for each Userstory
2. Decision about who has to do it and how long it probably take in days
3. Discussion about all the needed specifications
4. Creation of all needed Branches
5. Implementation of the the needed functions for the Userstory
6. Creation of all needed Tests
7. Checking for mistakes
8. Merging error-free code into develop

A Ticket is done if all of the steps above has been fulfilled and met the requirements below:

* Unit, Integration and System tests are available
* All tests worked without failure
* Documentation has to be done
* All known bugs have been solved

## Program languages

We are using following program languages:

#### Frontend:

* Typescript
* HTML
* CSS

#### Backend:

* Java
* SQL

## General coding guidelines

* The code have to be written in English.
* The documentation have to be written in English.
* The data types have to be selected carefully and has always be the best data types possible.
* The visibility of variables and functions should be the lowest possible.
* All files should be below 500 lines. A function should be below 40 lines, if there is a good explanation, more lines are allowed.
* Furthermore the [SOLID principles](https://www.digitalocean.com/community/conceptual_articles/s-o-l-i-d-the-first-five-principles-of-object-oriented-design) should be applied.
* Every name of a variable, function, class, interface and package should be named after its use. For example Data Transfer Objects should be named movieDTO.

### Frontend:

* In general the [Angular coding style guide](https://angular.io/guide/styleguide#angular-coding-style-guide) should be applied. For better understanding reading this guidelines, there will be some principles from the Angular coding style guide linked additionally.
* The [single responsibility principle](https://angular.io/guide/styleguide#single-responsibility) is a part of the SOLID principle and should be used in the frontend as well.
* The [LIFT principle](https://angular.io/guide/styleguide#lift) should be applied as well.
* The General Naming Guidelines should be followed.([details](https://angular.io/guide/styleguide#naming))
* If there is complex logic behind, it should be in the Service and not in the component. ([details](https://angular.io/guide/styleguide#delegate-complex-component-logic-to-services))

#### A Component contains the following files:

* .ts : This file contains the logic and is written in TypeScript.
* .html : This file contains the structure of the view page and is written in HyperText Markup Language.
* .scss : This file contains the styling and is written in Sassy Cascading Style Sheets.
* .spec.ts : This file contains test for this component and are written in Typescript.

### Backend

#### Kotlin

The Kotlin general naming guidelines should be followed (https://kotlinlang.org/docs/coding-conventions.html).

#### SQL

The SQL code should follow the rules described [here](https://about.gitlab.com/handbook/business-technology/data-team/platform/sql-style-guide/).

#### Log

- Log entries must be provided with meaningful log levels. Some examples of things you need to log in this task are:
  - "error" for severe, unexpected errors, such as:
    - Database inaccessible
    - Programming errors
  - "warn" for errors that can occur during normal operation and do not impact the system. For example:
    - Validation of request data fails
    - Request cannot be executed due to a conflict with other system data
  - "info" for user-performed actions, e.g., at the beginning of a REST endpoint method
    * format: "{HTTP method} | {function name}({function parameters\*}) 
    * \*user autentication can be left out of function parameters (no logging for @AuthenticationPrincipal e.g.)
    * \*parameters like of type MultipartFile or SseEmitter can also be left out of logs
    * example: `log.info { "GET | getPlannedActivity($id)" }`
  - "debug" for messages in complex code sections that can be valuable when troubleshooting problems
  - "trace" at the beginning of all methods that have not already been logged differently
    * format: "{Identifier for layer (S/P/?)} | {function name}({function parameters\*})  
    * \*parameters that do not make sense to log, like of type MultipartFile or SseEmitter can be left out of logs
    * example: `log.trace { "S | getPlannedActivity ($id, $userId)" }`
- In general, messages from level "info" and above should appear in the log. For the package in which the program itself resides (as opposed to libraries), at least "debug" should also be output.
- Exceptions must be logged exactly once.
- For exceptions representing unexpected, severe errors (see log level "error"), the full stack trace must be additionally written to the log. If an exception is wrapped, log the wrapping one, not the original exception, as the wrapping (outer) one has a longer stack trace and provides more information.
- The program must exclusively write outputs to standard output (stdout) and standard error output (stderr) via the logging framework.
- When exceptions are wrapped/thrown, the original exception, including the stack trace, must not be lost.
- The configuration of the logger must be done exclusively in the "application.yml" file. Do not use XML files for this purpose.
- When logging method calls, ensure that the parameters also appear sensibly in the log.
- It should be traceable to which HTTP request a log entry belongs.

## Validation

* Every input from outside the program has to validated.
* The validation process will be done in the service layer of the REST layer.
* There will be validation in the Frontend to increase the usability of the program, but the same validation has to be done in the service layer again.

## Documentation

All Interfaces have to be documented in English with JavaDoc. The documentation should include:

* A description of the function
* Input-parameters and their description
* Output-parameters and their description
* possible thrown exceptions and how they happen