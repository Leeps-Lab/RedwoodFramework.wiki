There is often a need to use timers in experiments and redwood provides two timer-based features. The simpler of the two is RedwoodSubject.timeout which behaves the same as the JavaScript setTimeout function but handles things like page refreshes safely. One limitation of this is that it is difficult to get all subject's timers to be synchronized. For this reason, the SynchronizedStopwatchService was created. This is a separate service which needs to be included in the experiment controller when required, as shown in the Continuous Matrix example:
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