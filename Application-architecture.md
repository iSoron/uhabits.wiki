# This page is still a draft!
***

# User Interface

Loop Habit Tracker is currently being refactored to follow the Model-View-Controller (MVC) architectural pattern. In this architecture, the user interface is divided into three layers, with the following responsibilities:

- Models
  - Encapsulate all low-level data structures and algorithms
  - Save and retrieve data from the database
- Views
  - Provide a graphical representation of the models
  - Update themselves whenever their associated models change
  - Capture low-level events sent by the system (such as mouse clicks) and redirect them to the controllers
- Controllers
  - Listen to events sent to them by the views, interpret these events, and emit higher-level events to their subscribers
  - Instruct the models to modify themselves
  - Call system functions

## Layers

### Views

* In this architecture, views are relatively smart. In particular, they do not rely on a presenter to update themselves (as is the case in MVP). Once a view is attached to a window and becomes visible to the user, the view is responsible for keeping itself up-to-date. This is done by using the [Observer pattern][1]. Upon getting attached to a window, the view subscribes to the models it relies on, and unsubscribes upon getting detached.

* Each view is associated with a controller. Whenever a low-level event, such as a mouse click, is sent by system to one the views, the view forwards that event to the controller, without any kind of processing. In the original MVC, these events were sent to the controllers directly.

* Views are not allowed to make any changes to the models, under any circumstances.

* Views are [composable][3]. That is, each view is usually composed of many child views. Each of these child views have their own controllers. Since they have been instantiated by the parent view, however, they should not make any changes to the model. Only the topmost controllers, instantiated by the activity itself, can modify data.

* Since views contain Android code and need a `Context` to get instantiated, they can only be tested via instrumented tests. Testing a view consists in rendering the view with different data, and then comparing its graphical output against some pre-rendered image.

### Controllers

* In some documents, controllers are described as the "glue" between the models and the views, or as the middleman. This is inaccurate. The views can read from the models directly, and the models can notify the views directly. If the controllers were to be removed, the application would still work, but would become read-only. It would also not be possible to navigate between screen, or activate menu items.

* Controllers receive low-level events from the views and propagate higher-level events to their listeners. For example, if the system sends an `onClick` event to a `CheckmarkButtonView`, the view then forwards this event to `CheckmarkButtonController`, and that controller emits `onToggled` to its listeners, after checking that the click was indeed valid.

* Controllers are allowed to make changes to the model, but they must do so by creating and executing a `Command`. Besides reducing duplication of business logic, the [Command pattern][2] makes the implementation of many features much easier. For example, multi-level undo. Commands can also be sent across the network, to allow for multi-device sync.

* Controllers do not contain any Android-specific code, and therefore are unit-testable.

### Models

* Models are at the bottom of the hierarchy and should not know anything about Views or Controllers.

* Collections of models are first-class. For example, a list of `Checkmark` objects is not simply `LinkedList<Checkmark>`, but an actual instance of the class `CheckmarkList`. In this way, behaviors and algorithms related to the collection of models have a proper place to live.

* Besides business classes, such as `Habit`, `Repetition` and `Checkmark`, the model layer also includes classes whose responsibilities are, for example, to load the data from the database and cache it in memory (`HabitCardListCache`) or to transform the data in order to make it more easy for a view to consume it (`HabitCardListAdapter`).

## Android-specific stuff

### Android Activities

In Android, the class `Activity` has a large number of completely unrelated responsibilities, including, among others:

1. To decide what happens when the code starts running, when it gets suspended, when the system runs out of memory, etc. In a typical desktop application, this would correspond to the `main()` function, and to the signal handlers. See, for example, the callbacks `onCreate`, `onDestroy` and `onLowMemory`.
2. To create a graphical window and to decide what is displayed inside of it. See methods such as `setContentView` and `findViewById`.
3. To receive user input through various means and to decide what to do with it. See, for example, the callbacks `onOptionsItemSelected` and `onBackPressed`.
4. To make requests to the system and to process the system's response. See, for example, `onRequestPermissionResult` and `getSystemService`.

For this reason, Activities are very prone to getting bloated with code from all three MVC layers, and to become God objects. In fact, it is not rare to see the same activity accessing the database, handling user input, modifying views and handling permissions. To avoid this, in our architecture, Activities are responsible **only** for managing the lifecycle of the application. Every other responsibility is delegated to other classes.

### Fragments

Fragments introduce a whole new level of complexity to the application lifecycle, while not providing any functionality that is not already available from custom views and activities. For this reason, Loop is being refactored not use them.

###

[1]: https://en.wikipedia.org/wiki/Observer_pattern
[2]: https://en.wikipedia.org/wiki/Command_pattern
[3]: https://en.wikipedia.org/wiki/Composite_pattern