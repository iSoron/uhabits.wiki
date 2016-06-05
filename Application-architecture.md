# This page is still a draft!
***

# User Interface

The user interface is currently being refactored to follow the Model-View-Controller (MVC) architectural pattern. In this architecture, code is divided into three layers, with the following responsibilities:

- Model
  - Encapsulates all low-level data structures and algorithms
  - Saves and retrieves data from the database
- View
  - Provides a graphical representation of the models
  - Updates itself whenever their associated models change
  - Captures low-level events sent by the system (such as mouse clicks) and forwards them to the controller
- Controllers
  - Receives events sent by the views and emits higher-level events to its subscribers
  - Instructs the models to modify themselves
  - Calls system functions

## Layers

### Views

* In this architecture, views are relatively smart. In particular, they do not rely on a presenter to update themselves (as is the case in MVP). Once a view is attached to a window and becomes visible to the user, the view is responsible for keeping itself up-to-date. This is done by using the [Observer pattern][1]. Upon getting attached to a window, the view subscribes to the models it relies on, and unsubscribes upon getting detached.

* Each view is associated with a controller. Whenever a low-level event, such as a mouse click, is sent by system to the view, it simply forwards that event to the controller, without any kind of processing.

* Views never make any changes to the models.

* Views are [composable][3]. That is, each view is usually composed of many child views. Each of these child views have their own controllers. Since these controllers have been instantiated by the parent view, however, they also do not modify the models. Only the topmost controllers, instantiated by the activity itself, modifies them.

* Since views contain Android-specific code and need a `Context` to get instantiated, they can only be tested via instrumented tests. Testing a view consists in rendering it with different data, and then comparing its graphical output against some pre-rendered image.

### Controllers

* In some documents, controllers are described as the "glue" between the models and the views, or as the middleman. This is not the case here. View read the models directly, and the models the views directly in case of any change. If the controllers were to be removed, the application would still work, but would become read-only. It would also not be possible to navigate between screen, and menu items would not work.

* Controllers receive low-level events from the views and propagate higher-level events to their listeners. For example, if the system sends an `onClick` event to a `CheckmarkButtonView`, the view then forwards this event to `CheckmarkButtonController`, and that controller emits `onToggled` to its listeners, after checking that the click was indeed valid.

* Controllers do not contain any Android-specific code, therefore they can be unit tested on the JVM. Testing a controller usually involves: (1) registering a mock listener, (2) sending low level events to the controller and (3) verifying that the mock received a high-level event.

* Controllers make changes to the model, but always do so by creating and executing a `Command`. Besides reducing duplication of business logic, the [Command pattern][2] makes the implementation of many complex features much easier. Multi-level undo is one example. Commands can also be sent across the network, allowing for multi-device sync. Commands are executed by a singleton instance of CommandRunner, which is injected in each controller using dependency injection.

* For controllers that run commands, the unit test should also verify that the desired command was given to the CommandRunner. In JVM unit tests, the singleton instance of CommandRunner injected into the controllers is actually a mock, so this can be done easily.

### Models

* Models are at the bottom of the hierarchy and do not know anything about Views or Controllers.

* Collections of models are first-class. For example, a list of `Checkmark` objects is not simply `LinkedList<Checkmark>`, but an actual instance of the class `CheckmarkList`. In this way, behaviors and algorithms related to the collection of models have a proper place to live.

* Besides business classes, such as `Habit`, `Repetition` and `Checkmark`, the model layer also includes classes whose responsibilities are, for example, to load the data from the database and cache it in memory (`HabitCardListCache`) or to transform the data in order to make it more easy for a view to consume it (`HabitCardListAdapter`).

## Android Implementation

### Android Activities

In Android, the class `Activity` has a large number of completely unrelated responsibilities, including, among others:

1. To provide an [entry point][entrypoint] for some piece of code in the application, and to route requests from the system to suspend, resume or terminate that piece of code. See, for example, the callbacks `onCreate` and `onDestroy`. In a typical desktop application, this would correspond to the `main()` function, and to the signal handlers. 
2. To create a graphical window and to decide what is displayed inside of it. See, for example, the methods `setContentView` and `findViewById`.
3. To receive user input through various means and to decide how to react. See, for example, the callbacks `onOptionsItemSelected` and `onBackPressed`.
4. To make requests to the system and to process the responses. They also receive other events sent by the system, even when no request was made. See, for example, `onRequestPermissionResult`, `getSystemService` and `onLowMemory`.

Because they have so many responsibilities, Activities are prone to keep growing over time until they become extremely complex. To avoid this, in our architecture, Activities are responsible **only** for managing the first responsibility on the list: managing the life-cycle of some piece of code. Every other responsibility is delegated to other classes. Handling the graphical window is managed by a `Screen`. Receiving and reacting to input is handled by a `Controller`. System messages and requests is handled by a `System`.

#### Screen

- A screen decides what should be rendered on the activity. That is, the screen calls the method `setContentView`. Since the topmost view contains many special elements that are useful for the controllers, such as toolbars and progress bars, it inherits from the abstract class `BaseRootView`. This class provides accessors to these widgets, and also hides some nasty implementation details, such as drawing the toolbar shadow correctly on any version of Android.

- A screen also decides what object should create and handle the options menu. This object inherits from `BaseMenu` and can be considered a controller. When the activity receives events such as `onCreateOptionsMenu` and `onOptionsItemSelected`, it forwards these events to the menu.

- A screen also decides when to start and finish a selection operation, and what object should handle the selection menu. In Android, when items are selected, the main toolbar is replaced by an alternative toolbar, which has an alternative menu. This involves the creation of an ActionMode and other things. The abstract class `BaseSelectionMenu` was created to hide all these details.

- The abstract class `BaseScreen` implements the behavior described above. Every other screen on the application inherits from it, and has as little Android code as possible.

#### Controller

- The controller associated with an activity is just a POJO. There is no abstract class `BaseController`. The only controller-like events sent to activities that we care about are related to menus, but these have already been taken care of. We do not forward events such as `onKeyDown`, since we do not use them.

### Fragments

Fragments introduce a whole new level of complexity to the application lifecycle, while not providing any functionality that is not already available from custom views and activities. For this reason, Loop is being refactored not use them.

[1]: https://en.wikipedia.org/wiki/Observer_pattern
[2]: https://en.wikipedia.org/wiki/Command_pattern
[3]: https://en.wikipedia.org/wiki/Composite_pattern
[entrypoint]: https://en.wikipedia.org/wiki/Entry_point