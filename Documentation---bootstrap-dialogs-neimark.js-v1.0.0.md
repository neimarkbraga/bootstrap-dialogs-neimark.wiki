# bootstrap-dialogs-neimark.js v1.0.0
A js plugin that displays dialog similar to javascript's alert, confirm, and prompt.
Dialogs are displayed in form of modal of Bootsrap, which means this plugin is dependent to Bootsrap.
<br /><br />
download the latest commit of bootstrap-dialogs-neimark.js v1.0.0 (https://github.com/neimarkbraga/bootstrap-dialogs-neimark/archive/c05748d89a4013654f544507a4dfb6703e4520ab.zip)
<br />
Requirements to run this plugin: 
* Bootstrap@v3.3.7  Framework
* jquery


***

## Getting Started
Link the files that are required to run the plugin<br />
```html
<!--jquery-->
<script type="text/javascript" src="node_modules/jquery/dist/jquery.min.js"></script>

<!--bootstrap-->
<link rel="stylesheet" href="node_modules/bootstrap/dist/css/bootstrap.min.css" />
<script type="text/javascript" src="node_modules/bootstrap/dist/js/bootstrap.min.js"></script>

<!--plugin-->
<script type="text/javascript" src="dist/bootstrap-dialogs-neimark.min.js"></script>
```

### Initialize
Put the new instance of plugin to a variable, in my example my variable name is myDialog, I will be calling all functions of plugin from myDialog

```javascript
$(document).ready(function () {
    var myDialog = new BootstrapDialog();
});
```
You can set some options to dialogs
```javascript
$(document).ready(function () {
    var myDialog = new BootstrapDialog({ //values below are the default values. this will be the options value if you will use the code above
        buttonClass: 'btn-default', //the button to be used on dialogs
        dialogTitleTag: 'h4', //the tag name of dialogs' title
        dialogSize: '', //size of dialogs. empty string is medium. Values you can use are: 'modal-lg', 'modal-sm'
        animation: true //turn on/off animation
    });
});
```

### Alert Function
Here is an example code to display an alert:<br />
```javascript
$(document).ready(function () {
    var myDialog = new BootstrapDialog();

    myDialog.alert('Your alert title', 'Your alert message to user', function () {
        console.log('alert callback!'); //executes when dialog closes or the user clicked ok
    });
});
```

### Parameters of alert function
* **title** (*String*) - your alert title
* **message** (*String*) - your alert message
* **callback** (*Function*) - callback function when dialog closes or the user clicked ok. No parameters since there is no return value.

### Confirm Function
Here is an example code to display a confirm dialog:<br />
```javascript
$(document).ready(function () {
    var myDialog = new BootstrapDialog();

    myDialog.confirm('Your confirm title', 'Your confirm message to user', function (err, result) {
        console.log('confirm callback! result: ' + result); //displays the answer of user true for yes, false otherwise
    });      
});
```

### Parameters of confirm function
* **title** (*String*) - your confirm title
* **message** (*String*) - your confirm message
* **callback** (*Function*) - callback function when the user clicked yes or no. Parameters:
    * **err** (*String*) - this will always be null, I put this just to standardize my code because usually callbacks first parameter is error message
    * **result** (*Boolean*) - the result of the dialog returns boolean - true for yes, false for no

### Prompt Function
Here is an example code to display a prompt dialog:<br />
```javascript
$(document).ready(function () {
    var myDialog = new BootstrapDialog();
   
    myDialog.prompt("Your Name", "What is your name?", function (err, result) {
        console.log(result); //displays the user's input
    });      
});
```
You can specify options for prompt dialog
```javascript
$(document).ready(function () {
    var myDialog = new BootstrapDialog();

   var promptOptions = {//values below are the default values. this will be the options value if you will use the code above
        label: '', //label for input
        type: 'text', //input type. example values are: email, number, password
        placeholder: '', //placeholder for input
        value: '', //predefined value of input
        required: true //if input is required or not. if this is true then the modal will not close unless if the input is filled up
    };

    myDialog.prompt("Your Name", "What is your name?", function (err, result) {
        console.log(result); //displays the user's input
    }, promptOptions);      
});
```

### Parameters of prompt function
* **title** (*String*) - title for your message
* **message** (*String*) - your message
* **callback** (*Function*) - a callback Function when the answer submitted by the user. Parameters:
    * **err** (*String*) - this will always be null, i put this just to standardize my code
    * **result** (*String*) - the value of user's input
* **options** (*String*) - options to customize the prompt dialog. The code above is the example of options