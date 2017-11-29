![matcha-logo](https://image.ibb.co/duxasw/Screen_Shot_2017_11_29_at_2_36_39_PM.png)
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
3. Manage the [data flow](#data-flow) between each steps.
4. Check for **errors** at each step, any occurring error is immediately returned
5. Log step description before each steps
6. Return the final result of the operation

### Models
**Steps are so tiny that you will never have to refactor:**
1. Located at `“matcha/server/models/”`
2. Models are imported with the path of their directory ex: `“matcha/server/models/user”`
3. They have two sub-directory, **steps** and **paths**:
   
   ***steps**: _Minimalist_ functions, highly _re-useable_. In Actions, each new function created should be thought as a step and coded that way. ex: `findUserByID.js` or `hashPassword.js`
   
   ***paths**: _General_ functions, exist only if needed in _2 or more_ action, always replace multiples functions defined in steps. ex: `find.jd` (will find any user matching the given object) 

4. You can access any steps or paths with `yourModel.yourStep(object);`

   ex: `user.updateConnection({id: 42, connected: 1312358dgadg78 })`

5. Arguments are objects that will be destructured ex:
         
   `const updateConnection = ({ id, connected }) => { ... };`

6. The return value is an object with only the new data `return { result: true };`
7. Models folder organisation goes like this:

![user_model](https://image.ibb.co/grQFaG/Screen_Shot_2017_11_29_at_5_29_11_PM.png)

### postgresql

not much to say