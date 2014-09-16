This walkthrough focuses on the main experiment page of the Discrete Matrix example and explains the Javascript and HTML code in detail.

## JavaScript

```
Redwood.controller("SubjectCtrl", ["$rootScope", "$scope", "RedwoodSubject", function($rootScope, $scope, rs) {
```
`Redwood` is the AngularJS application that is created by the redwood framework. The line above adds a controller to this application which will contain all the experiment code. AngularJS uses the Model-View-Controller (MVC) pattern where the controller is responsible for managing what is displayed in the view (defined by the html).

The above controller definition tells Angular that it needs three things (called dependencies), `$rootScope`, `$scope`, and `RedwoodSubject`. $rootScope and $scope are built-in objects that angular provides, and these form the 'model' part of the MVC pattern. $scope is used to contain the current state of the experiment and its properties are directly accessible in the view. Redwood creates some properties on $rootScope which are also directly accessible in the view. `RedwoodSubject` is the redwood subject library which is in the form of an angular service. The full names of these dependencies are specified as string values, while the function parameters can be used to specify aliases for these services, such as `rs` for `RedwoodSubject` in this example.

```
rs.on_load(function() {
```
The `on_load` function provides an entry point to the experiment. The given function is the first function to be called once the framework has loaded the current period.

```
  rs.config.pairs.forEach(function(pair, index) {
    var userIndex = pair.indexOf(parseInt(rs.user_id));
    if(userIndex > -1) {
      $scope.pair_index = index;
      $scope.user_index = userIndex;
      $scope.partner_id = pair[($scope.user_index + 1) % 2].toString();
    }
  });

  $scope.matrix = $scope.user_index === 0 ? rs.config.matrix : transpose(rs.config.matrix);
  $scope.round = 0;
```
All fields defined in the config.csv file are available via `rs.config`. The above code goes through the array of pairs to find the position of the current subject. It then sets a number of properties on the $scope object for use in the view and subsequent functions.

As will be shown later, any $scope property (such as `$scope.round`) can be referenced in the view html and whenever its value is changed, AngularJS will automatically update the displayed value in the view.

```
  rs.synchronizationBarrier('on_load').then(function() {
    rs.trigger("next_round");
  });
});
```
`rs.synchronizationBarrier` provides a means of waiting for other subjects to reach the same point before continuing. Each synchronization barrier requires a unique id, in this case 'on_load'. (If, for instance, a synchronization barrier is required for each round of a period, then include the round number in the id to ensure that each id is definitely unique within that period.) The `.then` function is used to provide the code that should be called once all subjects are at the same place. In this case it triggers a message, "next_round".

Redwood uses a messaging architecture where all state changes should be conducted by first sending a message to the server and then only performing the required actions in response to that message. This allows the framework to recover the experiment in the case of a page refresh.

`rs.trigger` is used to send a message to the server which can then be responded to using `rs.on()` as we will see later. 

```
$scope.onSelection = function(selection) {
  if($scope.inputsEnabled) {
    $scope.selection = selection;
  }
};

$scope.confirm = function() {
  if(!angular.isNullOrUndefined($scope.selection)) {
    $scope.inputsEnabled = false;
    rs.trigger("action", $scope.selection);
  } else {
    alert("Please select an action.");
  }
};
```
The above blocks define two functions on $scope which are used by the view to capture user input. Note that the first function `onSelection` sets a $scope property without triggering a message. In this case it is on purpose because we don't mind losing the current selection if the page refreshed. However, as soon as the user confirms their selection, we need to make sure that this isn't lost and so trigger a message "action". Another thing to notice is that we disable user input `$scope.inputsEnabled = false;` as soon as a selection is successfully confirmed, so that we prevent the possibility of a duplicate confirmation.

```
rs.on("action", function(value) {
  $scope.inputsEnabled = false;
  $scope.selection = value;
  $scope.action = value;
  rs.synchronizationBarrier('round_' + $scope.round, [$scope.partner_id]).then(function() {
    allocateRewards($scope.action, $scope.partnerAction);
    rs.trigger("next_round");
  });
});
```
This is the handler for the 'action' message triggered in the previous block. For this experiment we only support a single submission so note that `$scope.inputsEnabled = false;` is repeated here to ensure that user input is disabled. This is important since `$scope.confirm` won't be called during a page recovery because it wasn't triggered by a message, it was triggered by the user.

Also note the use of the round number in the synchronizationBarrier id to ensure that it is always unique.

```
rs.recv("action", function(sender, value) {
  if(sender == $scope.partner_id) {
    $scope.partnerAction = value;
  }
});
```
`rs.on()` is used for messages that sent by the current user. To receive messages from other users, use `rs.recv` as above. This block sets `$scope.partnerAction` which will then be updated in the view by Angular.

```
rs.on("next_round", function() {
  $scope.round++;
  $scope.rounds = $.isArray(rs.config.rounds) ? rs.config.rounds[$scope.pair_index] : rs.config.rounds;

  $scope.prevAction = $scope.action;
  $scope.prevPartnerAction = $scope.partnerAction;

  if($scope.round > $scope.rounds) {
    rs.next_period(5);
  } else {
    $scope.inputsEnabled = true;
  }
});
```
The block above handles the 'next_round' message by checking how many rounds are specified in the config and then either advancing to the next round or period. `rs.next_period` is used to advance the current subject to the next period. The subject will then wait at the beginning of the next period for all subjects to advance to that period. `rs.next_period` also accepts a delay parameter which delays advancing the period by a number of seconds, in this case 5.

```
var allocateRewards = function(ai, aj) {
  $scope.reward = $scope.matrix[ai - 1][aj - 1][0];
  rs.add_points($scope.reward);

  $scope.partnerReward = $scope.matrix[ai - 1][aj - 1][1];
};
```
This function allocates points to the subject according to the rewards matrix in the config file. `rs.add_points` is used to allocate points to the current subject.

```
var transpose = function(matrix) { //transpose a 2x2 matrix
  var transposed = [[[], []], [[], []]];
  for(var i = 0; i < 4; i++){
    var row = Math.floor(i/2);
    var column = i % 2;
    transposed[column][row] = [matrix[row][column][1], matrix[row][column][0]];
  }
  return transposed;
};
}]);
```
This last function is simply a helper function to transpose a rewards matrix so that each opposing subject has an inverse matrix.

```
Redwood.filter("action", function() {
  var actions = {
    1: "A",
    2: "B"
  };
  return function(value) {
    return actions[value];
  };
});
```
AngularJS provides a feature called 'filters'. A filter is simply a function that takes a value and returns a corresponding value. The power of filters is that they can be used directly from the view to achieve things like changing units of measure, localizing dates, etc. This particular filter just converts a number 1 or 2 into its corresponding label 'A' or 'B'.