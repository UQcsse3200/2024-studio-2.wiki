

## Test Cases:

### Test Case 1: The initial value of progress bar equals to 0
* Objective: Verify that the start value of progress bar is 0.
* Test Case ID: TC-1
* Description: When the start button is clicked, the system will navigate to the loading screen. The progress bar, which is one of UI components in loading screen, will have the value starts at 0.
* Preconditions: The application is running.
* Steps:
* 1. Click the start button.
* 2. Observe the progress bar.
* Expected Result: The progress bar should have no fill before it starts filling.
* Actual Result: [after testing].
* Status: [Pass/Fail].
* Other Method: Unit Testing.


### Test Case 2: The increase of progress bar's value by adding constant value.
* Objective: Verify that the progress bar's value is added 0.01f after first update().
* Test Case ID: TC-2
* Description: Only the progress bar is filled 1%.
* Preconditions: The progress value is added 0.01f in the update() function.
* Steps:
* 1. Click the start button.
* 2. Observe the progress bar.
* Expected Result: The progress bar should be filled 1% after 1/FPS seconds.
* Actual Result: [after testing].
* Status: [Pass/Fail]
* Other Method: Unit Testing.

### Test Case 3: The increase of progress bar's value by updating based on the resource loading progress.
* Objective: Verify that the progress bar's value is updated to reflect the same progress of loading resource after first update().
* Test Case ID: TC-3
* Description: Only the progress bar is filled x%.
* Preconditions: The progress value is updated to match the same progress of loading resource in the update() function.
* Steps:
* 1. Click the start button.
* 2. Observe the progress bar.
* Expected Result: The progress bar should be filled gradually in proportion to the resource loading progress. 
* Actual Result: [after testing].
* Status: [Pass/Fail]
* Other Method: Unit Testing.
