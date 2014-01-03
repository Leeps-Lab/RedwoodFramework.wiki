The RedwoodSubject object is defined in redwood2_subject.js and provides a comprehensive set of functionality to easily create redwood subject pages. In the example experiments, a local variable `rs` is created as an alias to RedwoodSubject.

This page describes each of the available functions in RedwoodSubject.

## create
The `create` function is the entry point into the user-defined experiment code and is called automatically once the browser has finished loading the page. A default (empty) `create` function is defined in RedwoodSubject but this should be overridden in the experiment code.

## on_load
```
@param {function} the event handler function
```
The `on_load` event is the first event that is triggered once the experiment page has loaded and all framework initialization is complete. This event should be used as the starting point for the experiment.

## trigger
```
@param {string} the event key
@param {object} (optional) an event value
```
This method is used to trigger a custom event that can then be handled to perform some functionality. The intended method for handling this type of event is the `on` method described below.

##on
```
@param {string} the event key
@param {function} the event handler function
```
