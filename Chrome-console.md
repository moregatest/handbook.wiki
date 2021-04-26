# Learn How to Use Chrome Command Line: Best Chrome Console Commands

> Complete guide on Chrome command line. Discover the full list of Chrome console commands & learn how to use Chrome command line with examples.

The Console panel of Chrome Developer Tools offers a variety of functions that developers or curious Internet visitors can exploit to improve websites. The Chrome Command Line API will help you achieve highly practical tasks in the easiest, time-saving way possible.

Some of the Chrome Console commands that we review in this tutorial are closely-related to the ones we discussed in the Console API tutorial.

You can consider the Chrome Command Line API as an instrument for you to inspect and select DOM elements, and start or end the JavaScript CPU profiling session. Selectors also play a huge role. Because of them, you can quickly find the needed objects or elements. For instance, you can quickly find the last evaluated expression.

However, the functionality does not end here. Thanks to convenient Chrome commands in this API, you can also keep track of DOM events, clear the history of the console and move object string representations to clipboard.

Furthermore, you can use functions that could be labeled as Source Console commands because they break functions on the Source panel and make debugging possible.

Chrome Command Line API also allows you to navigate between different panels quickly. Specific functions or objects will be opened in their corresponding tabs. For instance, DOM elements are displayed in the Elements panel.

If all of this seems complicated, no need to worry: this tutorial explains all of the functions in great detail!

Chrome Command Line API: Main Tips
----------------------------------

*   In this tutorial, we reveal the various functions the **Chrome Command Line API** of DevTools provides.
*   There is a collection of **functions** you can use on the Chrome DevTools Console panel to quickly perform **common tasks**.

Command Line API Explained
--------------------------

The functions in the Command Line API of the Chrome Developer Tools help to implement common tasks.

By utilizing such Chrome Console commands, you can:

*   **Select** and **inspect** DOM elements.
*   **Display** data in a format that can be read.
*   **Stop** and **start** the [profiler tool](https://stackify.com/what-is-code-profiling/).
*   **Monitor** DOM events.

We will go over these events one by one and briefly explain them and their usage.

Selectors for Objects and Elements
----------------------------------

Chrome commands allow you to select various objects and DOM elements.

### $\_

This will return the expression, evaluated the most recently.

![Chrome Command Line](https://www.bitdegree.org/learn/storage/media/images/36f86709-afca-478a-8fcf-c4b23e76285f.png)  
It may contain anything from simple values to objects with their own properties.

### $0 - $4

These functions refer to the history of what you have selected in the DOM interface of [Elements panel](https://www.bitdegree.org/learn/inspect-element).

**$0** function returns the last selected element, **$1** returns the second most recently selected one, **$2** the third recently selected one and so on.

The elements are returned in a collapsed form of the same HTML that you selected them.

![Chrome Command Line](https://www.bitdegree.org/learn/storage/media/images/792d5f72-8755-4ac2-b9bc-b97eedb473da.png)

### $(selector)

This will return the first element that has the corresponding CSS selector.

![Chrome Command Line](https://www.bitdegree.org/learn/storage/media/images/e1e77428-d1a1-4df8-8c79-acb4923bfc75.png)

It is an alias for the `document.querySelector()` function.

> **Warning:** This may conflict with the jQuery library, which uses the **$** symbol too, meaning it may be overwritten. Learn how to work around this [**here**](https://www.bitdegree.org/learn/jquery-selector).

### $$(selector)

This will return all elements that contain the corresponding CSS selector.

![Chrome Command Line](https://www.bitdegree.org/learn/storage/media/images/4e43a134-58ec-4b52-b721-4230086fe3d1.png)

Essentially, this selector works the same as `document.querySelectorAll()` function.

### $x(path)

Based on the **XPath** expression you provide, this will return an array of elements.

We should also explain the XPath and its usage.

Simply put, XPath is used to select nodes and node sets, based on the indicated expressions.

You can review the possible expressions to provide:

| Expression | What it does |
| --- | --- |
| node | Select all nodes that have the specified node name |
| / | Select from the root element. Starting the path with this will mean the expression as a whole represents an absolute path |
| // | Select elements from the node the path is currently selecting from, regardless of their location |
| . | Select the current node |
| .. | Select the parent node of the current node |
| @ | Select attributes |

For example, typing the command with the XPath expression **'//a'** would select all links in the document.

![Chrome Command Line](https://www.bitdegree.org/learn/storage/media/images/39b21b32-9b82-4260-9a4b-94388558870f.png)

Main Functions Described
------------------------

Now that we have the selectors explained, we can get to the functions. Many of them are similar to the ones that the [Console API](https://www.bitdegree.org/learn/chrome-console-api) provides.

### clear()

This function clears the console.  
`clear()`

### copy(object)

It allows you to copy a string representation of the object you selected into the clipboard.  
`copy(object)`

### debug(function)

Once the function you specify in the brackets is called, the debugger is initiated and breaks the function inside the [Sources panel](https://www.bitdegree.org/learn/edit-webpage-chrome). This is one of the Source Console commands that we mentioned before. After it is implemented, you can analyze the code and debug it.  
`debug(function)`  
![Chrome Command Line](https://www.bitdegree.org/learn/storage/media/images/566a608d-34ad-4cd4-bf5b-a045514511b4.png)

### undebug(function)

Stop the debugging of the function (if debug() has been called), so the debugger does not get invoked once the function starts executing.  
`undebug(function)`

### dir(object)

Alias for the `console.dir()` function.

It displays properties of JavaScript objects or DOM elements in a list.  
`dir(object)`

![Chrome Command Line](https://www.bitdegree.org/learn/storage/media/images/54a69c9d-9243-4167-a788-90600b401f81.png)

### dirxml(object)

It has the same function as the `console.dirxml()` command.

It shows an XML representation of the selected object, as depicted in the Elements panel.  
`dirxml(object)`

### inspect(object/function)

This is used to open and select specified objects or functions in the corresponding panels.

For example, if you select a DOM element, it will be displayed in the Elements panel.

If a function is specified, the file (containing the function) will be opened in the Sources panel.  
`inspect(object/function)`  
![Chrome Command Line](https://www.bitdegree.org/learn/storage/media/images/9ed7b187-1846-49ee-92dc-dddc2314c81a.png)

### getEventListeners(object)

Use this to return the event listeners that are registered on objects, passed as parameters.

If multiple listeners are registered for one object, you will receive an array, containing a member of every listener.

Objects can be expanded to view their details.  
`getEventListeners(object)`  
![Chrome Command Line](https://www.bitdegree.org/learn/storage/media/images/36285ff0-fa6b-415c-8463-dccf371da4d4.png)

### keys(object)

This object displays properties of the specified object.  
`keys(object)`  
![Chrome Command Line](https://www.bitdegree.org/learn/storage/media/images/01c3cb88-8b0b-4bde-96af-65df94bfd612.png)

### values(object)

This object shows the property values of the specified object.  
`values(object)`  
![Chrome Command Line](https://www.bitdegree.org/learn/storage/media/images/a32956f7-7894-4cc7-a759-b19187315fa0.png)

### monitor(function)

Allows you to start monitoring a function.

After you run this function, the console is set to log whenever the specified function is called. This log also specifies the parameters the function was called with.  
`monitor(function)`  
![Chrome Command Line](https://www.bitdegree.org/learn/storage/media/images/6e0ddf5e-a3c2-44b9-aa48-da206a99404f.png)

### unmonitor(function)

It allows you to stop monitoring a function.  
`unmonitor(function)`

### monitorEvents(object, \[events, ...\])

It starts monitoring an object for events.

When an event (or only the specified event if it is passed as a parameter) occurs on the specified object, the event object is logged to the console.

It should also be noted that there are ways to specify a set of events via keywords. This table lists all of them:

| Event type | Specific events it includes |
| --- | --- |
| mouse | click, dbclick, mouseup, mousedown, mouseover, mousemove, mouseout, mousewheel |
| key | keypress, keydown, keyup, textInput |
| touch | touchmove, touchstart, touchend, touchcancel |
| control | scroll, resize, focus, zoom, select, blur, submit, change, reset |

This how the syntax of this command looks:  
`monitorEvents(object, [events, ...])`  
![Chrome Command Line](https://www.bitdegree.org/learn/storage/media/images/dd572a48-3716-4421-acc3-534b0f66adce.png)

### unmonitorEvents(object, \[events, ...\])

It stops monitoring an object for events.  
`unmonitorEvents(object, [events, ...])`

### profile(\[name\])

Begins a profiling session.

The profiling session is used to create a profile, allowing you to inspect the runtime performance by recording the CPU usage by JavaScript.

The profile is then saved to the [Memory panel](https://www.bitdegree.org/learn/chrome-memory-tab).  
`profile([name])`

### profileEnd(\[name\])

Completes the currently running, or the specific currently running, profiling session.  
`profileEnd([name])`

### table(data, \[columns, ...\])

Alias for the **console.table()** function.

Creates a table from the array of objects you provide.  
`table(data, [columns, ...])`

![Chrome Command Line](https://www.bitdegree.org/learn/storage/media/images/137275c9-7a9b-47b9-9680-86a8466de59e.png)

Chrome Command Line API: Summary
--------------------------------

*   This tutorial introduced you to the **Chrome Command Line API** of DevTools.
*   There are many functions, designed to simplify the most common tasks developers implement in DevTools: inspecting **DOM** elements, profiling the **CPU** usage by JavaScript, monitoring **events** or **functions**, and many others.


[Source](https://www.bitdegree.org/learn/chrome-command-line)