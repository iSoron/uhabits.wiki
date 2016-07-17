# Integration with Tasker

**NOTE: This page describes a feature that is not available yet.**

[Tasker][1] is an Android app which performs tasks automatically based on triggers. By using Tasker together with Loop Habit Tracker, it is possible, for example, to add or remove checkmarks automatically upon arriving a certain place, upon scanning an NFC tag, or after receiving an SMS.

All actions for controlling Loop are based on Intents. To create an intent task in Tasker, first create an empty task, press the plus button, select `System` and `Send Intent`. Fill the form according to the instructions below. Any field not specified should be left blank. The number in the `data` field corresponds to the id number of the habit, which can be seen in the statistics page.

## Available actions

### Add checkmark

* Action: `org.isoron.uhabits.ACTION_ADD_REPETITION`
* Cat: Default
* Data: `content://org.isoron.uhabits/habits/4`
* Target: Broadcast receiver

### Remove checkmark

* Action: `org.isoron.uhabits.ACTION_REMOVE_REPETITION`
* Cat: Default
* Data: `content://org.isoron.uhabits/habits/4`
* Target: Broadcast receiver

### Toggle checkmark

* Action: `org.isoron.uhabits.ACTION_TOGGLE_REPETITION`
* Cat: Default
* Data: `content://org.isoron.uhabits/habits/4`
* Target: Broadcast receiver

[1]: https://play.google.com/store/apps/details?id=net.dinglisch.android.taskerm&hl=en