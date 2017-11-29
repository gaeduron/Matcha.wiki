![matcha-logo](https://cdn.dribbble.com/users/5976/screenshots/2177131/open-uri20150803-3-ctg323)
# Welcome to the Matcha wiki!

## Summary
* [Introduction](#introduction)
* [Server](#server)
   * [Architecture](#architecture)
      * [Socket](#socket)
      * [Actions](#actions)
      * [Models](#models)
      * [Postgresql](#postgresql)
   * Tools
      * Logger
      * MyErrors
* Client
   * To-Do
---
## Introduction
This Wiki is here to help contributors work independently and easily use others tools.
Every change to the **architecture** or creation of new **tools** is documented here.

## Server
HTTP is used only for the first request, where server send the React application.
All others request to the server will use WebSockets. 

## Architecture
![architecture-schema](https://image.ibb.co/eeWksw/Screen_Shot_2017_11_29_at_4_22_32_PM.png)
### Socket
**Everything start with a socket listener:**
1. Located at `“matcha/server/socket/listeners/myListener.js”`.
2. This socket listener call the associated _[Action](#action) function_.
3. Look for errors in the _Action response_ ex:
`{ error: 'Oups, something went wrong' }`
4. Log and Emit, the _Action response_. Errors are always emitted to `'notify_error'`.

### Action
**The Action function manage all the Steps:**
1. Located at `“matcha/server/actions/MyAction.js”`.
2. It import all needed Models, like the user model.
3. Manage the data flow between each steps.
4. Check for errors at each step, any occurring error is immediately returned
5. Log each successful action
6. return the final result of the operation

### Models
Steps are so tiny that you will never have to refactor:
Are located at “matcha/server/models”
Each steps are managed by the associated model (user.validatePassword(user))
Steps are atomic, they can’t do less.
But multiples steps can form a path if often used in the same order.
Input is an object that will be destructured (validatePassword({ password }))
Output is an object with only the new data ({ result: true })
Models folder organisation goes like this:
user/
index.js
steps/
passwordValidation.js
findByID.js
create.js
paths/
registration_validation.js
find.js

### postgresql

not much to say