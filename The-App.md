## Visual Coponents
![Visual Components](todoApp/visualComps.png)

   - A. Input field to insert a ToDo
   - B. To Do unchecked (task uncomplete)
   - C. To Do checked (task completed)
   - D. Toggle buttons to view respective items:
      - All: All items, completed & uncompleted
      - Active: Tasks to be completed
      - Completed: Tasks completed
   - E. Toggle All button: Check or uncheck all items
   - F. This button will clear all the tasks that had been completed
   - G. Counter of remain tasks to be completed
# How it Works
So, essentially the app are based on [MVC](https://github.com/Atileon/OC-p8/wiki) pattern. What it means? lets explain this into a graphic

![MVC](todoApp/processMVC.png)

>Source: _[Wikipedia](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller)_

- The model is responsible for managing the data of the application. It receives user input from the controller.
- The view means presentation of the model in a particular format.
- The controller responds to the user input and performs interactions on the data model objects. The controller receives the input, optionally validates it and then passes the input to the model.

## File structure (js)

```
├── js
|  ├── app.js
|  ├── controller.js
|  ├── helpers.js
|  ├── model.js
|  ├── store.js
|  ├── template.js
|  └── view.js
```
On the next section we will focus on the MVC pattern.

Now I will explain fastly the another files:

### template.js
This file contains how the name say: the template for the application that would be manipulated by the View component of MVC

![templateJs](todoApp/templateJs.png)

### store.js
This file **store** the data inserted on our application and would create an storage on the client side

![storeJs](todoApp/storeJs.png)

## The MVC

Well, 

