Introduction

This guide will walk you through the steps necessary for using data in a regular HTML / javascript page using jQuery.
Prerequisites

This guide assumes you already have Apache Tomcat application server up and running. Good instruction can be found on the apache site for setting up and configuring Tomcat. It is recommended to use the latest version available. It also assumes you have completed the previous tutorial Getting_Started_5min. If you have not completed that tutorial it is recommended you do so first.
Tutorial

    Download the latest version of todo-<version>.html
    re-name to todo.html
    Download the latest version of todo-<version>.css
    re-name to todo.css
    copy to the <tomcat-install-dir>/webapps/ROOT/ directory
    if not started, start tomcat
        review the log file at <tomcat-install-dir>/logs/catalina.out
        barring any permission issues you should see a message in the log stating the data services listener is up 
    open a bowser (tested with chrome) to http://localhost:8080/todo.html
    right click anywhere inside the screen and choose "view source"
    notice this is a basic HTML page. There are no server side languages being used.
    a quick scan past the javascript code shows a div that will hold a list of items returned and a form that will allow the user to edit a selection. This is a very common scenario and now is very easy using our http://localhost:8080/ds/todo web service that we created earlier with just a few clicks in the console.
    the magic is actually being done by the javascript code we skipped over. Scroll back up to the top and notice that we are including the jQuery library 1.9.1 (minimized version) from the google api hosted location. You could have just as easily downloaded the version you wanted locally to your project (ROOT in this case) and referenced it from there instead.
    when the DOM is loaded jQuery will attempt to execute the

    $(document).ready(function() {
                    listTodos();
                });

which in this case we have added some code to call the listTodos() function. This function calls our http://localhost:8080/ds/todo to get back the data as JSON. For each data record returned it creates a div showing the todo item description and we add the text "(Completed)" to the end if we marked it as completed.

    each div will call a function clickTodo() with its values when selected. The function essentially sets up the form fields below with the current values for editing.
    If the user clicks the checkbox for completion a hidden field is updated so it can always be passed with the value we expect for updating.
    when the user submits the form we intercept the submission and instead submit the PUT request via Ajax. Ajax basically tells the browser to asynchronously send the request in the background and then call a function on success or failure instead of changing the current page. Our success function displays an alert showing the number of database records updated and then attempts to rebuild the list at the top showing the changed values. Our failure function just alerts whatever error is returned from the server.
    If you completed the previous Getting_Started_5min tutorial you should see your sample todo item you created. To keep things simple the page only updates existing information. If you do not see your record you should complete the getting started guide which creates the record though the test dialog.
    clicking on a todo item should populate the fields below for editing the chosen record
    Check the completed flag and click submit. You should see the values change in the list above and add the (Completed) text to the entry. It is important to note that the ordering of fields is very important. The question marks in your SQL statements are replaced by order not by name. Extra parameters are ignored. For this reason, it is important to place the hidden fields before our checkbox or button.
    If you ever think the data might not be returning correctly you can always open a new tab in your browser and go to http://localhost:8080/ds/todo. It will display the raw data that the list on the top of the page is built on. You can also check your log file for tomcat (catalina.out). More detailed log messages with stack traces will show up there if needed.
        This completes the 5 minute tutorial showing how to consume the REST data services you configure in the console. A good training exercise would be to rename the Submit button to "Update Todo" and add a "Add Todo" button and a "Delete Todo" button. Create functions for the add and delete operations and wire them up. HINT: copy the updateTodo code to each one. Change the type from from.attr('method') to "POST" or "DELETE". Remember, REST maps different request methods to database operations by default:

        GET->Query
        POST -> Insert
        PUT -> Update
        DELETE -> Delete

You might be interested in checking out the Packaging and Deploying fundamentals tutorial next. 