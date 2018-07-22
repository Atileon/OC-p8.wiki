## Overview

View that abstracts away the browser's DOM completely.

```javascript
function View(template) {
      this.template = template;

      this.ENTER_KEY = 13;
      this.ESCAPE_KEY = 27;
      //Query Selectors on DOM
      this.$todoList = qs('.todo-list');
      this.$todoItemCounter = qs('.todo-count');
      this.$clearCompleted = qs('.clear-completed');
      this.$main = qs('.main');
      this.$footer = qs('.footer');
      this.$toggleAll = qs('.toggle-all');
      this.$newTodo = qs('.new-todo');
   }
```
It has two simple entry points:

### View.bind

- ___bind(eventName, handler) ->___ Takes a todo application ___event___ and registers the ___handler___ (see [Controller](https://github.com/Atileon/OC-p8/wiki/Controller))

![View.bind](todoApp/viewBind.png)

### View.render
- ___render(command, parameterObject) ->___ Renders the given command with the options (see [Controller](https://github.com/Atileon/OC-p8/wiki/Controller))

![View.render](todoApp/viewRender.png)

***[Previous < Model](https://github.com/Atileon/OC-p8/wiki/Model)*** -------/-------/------- ***[Next > Controller](https://github.com/Atileon/OC-p8/wiki/Controller)***