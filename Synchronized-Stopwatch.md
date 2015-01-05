There is often a need to use timers in experiments for things like automatically advancing the period after a certain amount of time, or restricting input for a certain amount of time, etc. Redwood provides two timing-related features.   
The simpler of the two is the _timeout_ function `RedwoodSubject.timeout(...)` which behaves in the same way as the JavaScript setTimeout function except that it is integrated into the redwood framework so that things like page refreshes are handled safely. The _timeout_ function is useful for adhoc delays and timing-related functions and does not include synchronization between subjects. For example, it would be useful when needing to disable a particular subject's inputs for a period of time.  
For more demanding requirements such as a continuous time-based experiment, Redwood includes a SynchronizedStopwatch service. This service provides a stream of timed _ticks_ that are synchronized between multiple subjects. _SynchronizedStopwatch is a separate service which needs to be included in the experiment controller when required, as shown in the Continuous Matrix example:
```
Redwood.controller("SubjectCtrl", ["$rootScope", "$scope", "RedwoodSubject", 'SynchronizedStopWatch', function($rootScope, $scope, rs, SynchronizedStopWatch) {
```
An instance of a stopwatch is created using the getInstance function. The stopwatch can then be can then be configured by setting a number of parameters as follows:
```
$scope.clock = SynchronizedStopWatch.instance()
    .frequency(CLOCK_FREQUENCY)
    .onTick(function(tickNumber) { /*do stuff*/ })
    .duration(rs.config.period_length_s)
    .onComplete(function() {
        rs.trigger("simulation_complete");
    });
```

   * `frequency` takes a number in Hz, indicating the number of 'ticks' per second.  
   * `onTick` takes a function which is called on every tick with the tick number as an argument.  
   * `duration` takes a number indicating how many seconds the stopwatch should run for.  
   * `onComplete` takes a function which is called when the stopwatch is complete (immediately after the final tick)  

Once the stopwatch has been configured it can be started using the `start` method:
```
$scope.clock.start();
```

A convenience method, `getDurationInTicks` is also available to provide the number of ticks in the given duration.

NOTE: The stopwatch will complete after an integer number of ticks. The number of ticks is calculated as: `Math.floor(duration * frequency)`.