The source code of Loop Habit Tracker follows, for the most part, standard Java style guidelines. This page describes places where it differs. Please, make sure that your pull requests follow these guidelines closely.

##### Placement of braces

You should follow the Allman indentation style. That is, braces are placed in a new line. They are optional for single-line blocks. Lines should be indented with 4 spaces, not tabs. For example:

    public void onClick()
    {
        something();
        somethingElse();
    }

##### Method complexity

Methods should be short, self-documented and not nested very deeply. In general, methods should have no more than 15 lines, and contain no more than two sub-levels (for example, one `for` loop inside an `if` block). You should **not** include comments to explain what certain sections of your code are doing. If you feel the need to do this, your methods are probably too long, and should be broken down into smaller and more self-evident methods.