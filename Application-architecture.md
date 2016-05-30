##### (This page is still a draft)

Loop Habit Tracker is currently being refactored to follow the Model-View-Controller (MVC) architectural pattern. In this architecture, the application is divided into three layers, with the following responsabilities:

- Models
  - Encapsulate low-level data structures and algorithms
  - Save and retrieve data from the database
  - Notify subscribers whenever the data changes
- Views
  - Provide a visual representation of the models
  - Subscribe to models, and update themselves whenever they change
  - Capture low-level system events (such as mouse clicks) and propagate higher-level events to parent views or controllers
- Controllers
  - Listen to high-level events emitted from root views
  - Perform changes on the model
  - Call system functions

## Layers

### Views

* In this architecture, views are relatively smart. In particular, they do not rely on a presenter to update themselves (as is the case in MVP). Once a view is attached to a window and becomes visible to the user, the view is responsible for keeping itself up-to-date. This is done by using the [Observer pattern][1]. Upon getting attached to a window, the view should subscribe to the models it relies on, and unsubscribe upon getting detached.

* Views themselves are also observable. Whenever a low-level event, such as a mouse click, is sent by system to one the views, the view should interpret that low-level event and propagate a higher-level event to its listeners. For example, if the system sends an `onClick` event to a `CheckmarkButtonView`, the view should then send an `onCheckmarkToggled` to its listeners.

* The controller is subscribed to the topmost view in the view hierarchy, and receives very high-level events from it, describing the actions that the user wants to perform. For example, after the user completes the form for adding a new habit and clicks the submit button, the topmost view should emit `onAddHabit(Habit habit)` to the controller. Note that the controller never receives low-level events such as mouse clicks.

* Views are not allowed to make any changes to the models, under any circumstances.

### Controllers

* In some documents, the controllers are described as the "glue" between the models and the views, or as the middleman. This is inaccurate. Views and models communicate directly. If the controllers were to be removed, the application would still work, but would become read-only.

* Controllers are allowed to make changes to the model, but they must do so by creating and executing a `Command`. Besides reducing duplication of business logic, the [Command pattern][2] makes the implementation of many features much easier. For example, multi-level undo. Commands can also be sent across the network, to allow for multi-device sync.

* Controllers should not contain any Android-specific code.

### Models

* Models are at the bottom of the hierarchy and should not know anything about Views or Controllers.

* Collections of models are first-class. For example, a list of `Checkmark` objects is not simply `LinkedList<Checkmark>`, but an actual instance of the class `CheckmarkList`. In this way, behaviors and algorithms related to the collection of models have a proper place to live.

[1]: https://en.wikipedia.org/wiki/Observer_pattern
[2]: https://en.wikipedia.org/wiki/Command_pattern
