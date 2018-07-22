## Visual Components
![Visual Components](todoApp/visualComps.png)

   - A. Input field to insert a ToDo
   - B. To Do unchecked (task uncomplete)
   - C. To Do checked (task completed)
   - D. Toggle buttons to view respective items:
      - ***All***: All items, completed & uncompleted
      - ***Active***: Tasks to be completed
      - ***Completed***: Tasks completed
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

### Template
This file contains how the name say: the template for the application that would be manipulated by the View component of MVC

![templateJs](todoApp/templateJs.png)

### Store
This file **store** the data inserted on our application and would create an storage on the client side

![storeJs](todoApp/storeJs.png)

### Helpers
This file contain helper functions that could be called frequently in this case there are some computation that could be do it frequently. Maybe the snapshot of a piece of this helpers could help you figure out:

![helpersJs](todoApp/helpersJs.png)

[Go to Top](https://github.com/Atileon/OC-p8/wiki/The-App)
## The MVC

Well, here we are, the essential components _(files)_ of our app.

### App
First of all let see the **app.js** file which encloses all the modules where you will see practically how these works (see comments):

```javascript
function Todo(name) {
      //Db on client created
		this.storage = new app.Store(name);
      // Model that manipulates the storage
		this.model = new app.Model(this.storage);
      // Template created
		this.template = new app.Template();
      // View that manipulates the Template
		this.view = new app.View(this.template);
      // Controller that iterates with view on model
		this.controller = new app.Controller(this.model, this.view);
	}
```
>_Giving a **name** to our ToDo thus that would be the name of the **storage**_
```javascript
   let nameTodo = 'todos-vanillajs';
```
>_Creation of our app_
```javascript
	var todo = new Todo(nameTodo);
```
>_This function set the view takin as reference the anchor part of the URL (see note below)_
```javascript
   function setView() {
      todo.controller.setView(document.location.hash);
   }
```
>_So, when the home page loads the setView would take the value of ' / ' Thus the first view displayed would be "all items (**ToDos**)"_
```javascript
   $on(window, 'load', setView);
```
>_When the **"window's hash"** changes the setView place the view with the respective hash: i.e '#active' will display the Tasks uncompleted of our ToDo_
```javascript
   $on(window, 'hashchange', setView);
```
> ___Notes___: For more information about location.hash go to [w3schools](https://www.w3schools.com/jsref/prop_loc_hash.asp) or about the Window.location go to [MDN web docs](https://developer.mozilla.org/en-US/docs/Web/API/Window/location)

___[Go to Top](https://github.com/Atileon/OC-p8/wiki/The-App)___ -------/-------/------- ___[Next -> Model](https://github.com/Atileon/OC-p8/wiki/Model)___