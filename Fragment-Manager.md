# Fragment Manager

## Reusing fragments in the Backstack
**Question**:
* is it recommended to reuse fragments in the backstack if they need to be displayed on screen again?

**Scenario**:
* User performs actions that causes fragments to be swapped in and out of a common `ViewGroup` container.
* `Fragment 1`, then `Fragment 2`, then `Fragment 3` were added then removed from the screen.
* All fragment transactions use the `replace()` action, and save the resulting transactions to the backstack.
* The backstack now looks like this:
    * `2: Transaction that removed Fragment 2 and added Fragment 3`
    * `1: Transaction that removed Fragment 1 and added Fragment 2`
    * `0: Transaction that added Fragment 1`
* User then navigates back to `Fragment 1`.
* Rather than creating a new instance of `Fragment 1`, is there a way to retrieve it off the backstack to save memory and CPU cycles?

**Answer**:
* It **_appears_** to be safe to use the `findFragmentByTag` function in a fragment manager to retrieve fragment instances that can be reused.
* `findFragmentByTag` searches through all fragments that are still present within the activity, and if no match is found it searches through all fragments referenced by the backstack.

**_NOTE_**:
* I have not done a complete review of the Android framework to rule out any gotchas that may occur from following this approach.
* Hence, the "**_appears_**" caveat.  It might help to look at `FragmentPageAdapter` to see how this is handled, but I suspect that it probably does use the lookup function mentioned above.

See below for the [rationale behind the suggested approach](#rationale-behind-suggested-approach)

### Rationale behind suggested approach
Answering this question required getting answers to the questions listed below.  Questions below are best read in the order listed.

1. [What does findFragmentByTag do?](#fragment-lookup)
    * Searches through all fragments in an activity by tag and returns the first match.
    * This function first searches through all fragments that have been added and are still added to the activity.
        * This initial search looks through the `mAdded` fragment list.
    * Then it searches through all fragments that are sitting in the backstack if no match is found.
        * This subsequent search looks through the `mActive` fragment list.
1. [What are the mAdded and mActive lists?](#madded-and-mactive-fragment-lists)
    * **mAdded**:
        * Contains fragments that have been added and not removed or detached from the activity.
        * These fragments are privileged in the sense that they can:
            * Respond to events such as:
                * low memory events
                * configuration changes
            * Display custom menus and respond to menu item selections.
    * **mActive**:
        * A superset of `mAdded` that includes all fragments referenced by any `FragmenTransaction` objects in the backstack.
        * Fragments that are **NOT** in `mAdded` will not be able to respond to events or display custom menus.
    * **What events modify these two fragment lists?**
        * `mAdded`
            * a fragment is added to this list if the fragment is added to the activity.
            * a fragment is removed from this list if:
                1. the fragment is removed from the activity.
                1. the fragment is detached from the activity.
        * `mActive`
            * a fragment is added to this list if the fragment is added to the activity.
            * a fragment is removed from this list **ONLY** if the fragment is removed from an activity, and there are no longer any other references to it in the backstack.

1. [What does the moveToState() method do?](#fragmentManagermoveToState)
    * This method is crucial to understanding fragment lifecycle states.
1. [Is it safe to reuse a fragment from the backstack?](#is-it-safe-to-reuse-a-fragment-from-the-backstack)
    * fragments referenced by transactions on the backstack are only found in the `mActive` fragment list in the fragment manager.
    * reusing a fragment from the backstack appears to be safe because of the conditions that must be met for a fragment to be removed from the `mActive` list.

#### Fragment Lookup
First, it's important to understand what `fragmentManager.findFragmentByTag()` actually does.

1. `mAdded` and `mActive` are of type `ArrayList<Fragment>` and are member variables in `FragmentManager`.
1. The function first searches for a fragment with a matching tag in reverse order in member variable `mAdded`.
1. If no fragment is found it searches `mActive` in the same way.
1. Returns the first encountered match.

The reverse order searching is an attempt to cut down on the run time since it's most likely that more recently added fragments are in higher demand than fragments introduced a while ago.

Here's the source from [FragmentManager.java](https://github.com/android/platform_frameworks_support/blob/39b32a9feea6b821d6a5c92202c400aa1f252200/v4/java/android/support/v4/app/FragmentManager.java#L1341):

```java
    // In FragmentManagerImpl

    public Fragment findFragmentByTag(String tag) {
        if (mAdded != null && tag != null) {
            for (int i = mAdded.size() - 1; i>=0; i--) {
                Fragment f = mAdded.get(i);
                if (f != null && tag.equals(f.mTag)) {
                    return f;
                }
            }
        }
        if (mActive != null && tag != null) {
            for (int i = mActive.size() - 1; i>=0; i--) {
                Fragment f = mActive.get(i);
                if (f != null && tag.equals(f.mTag)) {
                    return f;
                }
            }
        }
        return null;
    }
```

#### mAdded and mActive Fragment Lists
`mAdded` and `mActive` are member variables of `FragmentManager` instances and are of type `ArrayList<Fragment>`.

There is little documentation on the purpose of these two fields, so understanding exactly what they are and what they do requires a deep look at the `FragmentManager` and `FragmentTransaction` classes.

An overview of these two lists was posted as a [response to a Stack Overflow question](http://stackoverflow.com/a/32348503/603960).

##### mAdded
* **Overview**
    * Contains fragments that have been added and not removed or detached from the activity.

* **Purpose**
    * The `mAdded` list is used to filter fragments that should respond to some select activity lifecycle events.
        * These fragments can be thought of as privileged in a sense.
        * The fragment lifecyle responds to the lifecyle events of its host activity.  This is because a fragment cannot stand on its own; to be displayed on screen it must be attached to an activity and it's view heirarchy must follow suit as well.
    * The **ONLY** activity lifecycle events that are passed to `mAdded` fragments and not to the entire `mActive` fragment list are:
        * `onLowMemory()`
        * `onConfigurationChanged()`
        * `onMenuItemSelected()`
        * `onCreatePanelMenu()`
        * `onPanelClosed()`

* **Events that update mAdded**
    * Adds elements to `mAdded`:
        * a fragment is added to the activity
    * Removes fragments from `mAdded`:
        * a fragment is removed from the activity
        * a fragment is detached from the activity

##### mActive
* **Overview**
    * A fragment list superset of `mAdded` that includes all fragments referenced by any `FragmenTransaction` objects in the backstack.
    * Any fragments that are **NOT** in `mAdded` but in `mActive` will not be able to respond to events or display custom menus.

* **Purpose**

The `mActive` fragment list serves two purposes:

1. **It is a catalog for all fragments that are tied to an activity.**  This is important for the following reasons:
    * When an activity needs to save its state, it must save the state of all of its fragments.  Since the `mActive` list contains all fragments, when serializing, the framework only needs to store this list.  The `mAdded` list is serialized as an array of integers, which are indexes into the `mActive` list.
    * When restoring the state of an activity, the fragment manager state must also be restored.  The `mActive` list is used to restore the `mAdded` fragment list, since the serialized `mAdded` list is simply a list of integer indices.
    * As an activity goes through its lifecycle, it needs bring all of its fragments along through their respective lifecycles.
        * The fragment manager for the activity is responsible for bringing all fragments to the correct state.  This involves inflating view hierarchies for fragments that are visible on screen and calling the correct lifecycle methods on each fragment.
        * To ensure completeness, the fragment manager will look at all fragments in `mActive`, not just those in `mAdded`.
1. **It holds all fragment objects that the backstack refers to**.
    * This allows lookups to be performed on all fragments contained in the backstack history.

* **Events that update mActive**
    * Adds elements to `mActive`:
        * a fragment is added to the activity
    * Removes fragments from `mActive`:
        * when a fragment is removed from an activity, and there are no longer any other references to it in the backstack, the fragment is removed from `mActive`.

##### Supporting Documentation
See comments added in each code block.  All code snippets are from the [Android platform_frameworks_support repo](https://github.com/android/platform_frameworks_support/blob/39b32a9feea6b821d6a5c92202c400aa1f252200/v4/java/android/support/v4/app/FragmentManager.java#L413)

* **What events cause updates to** `mAdded`**?**

* **What events cause updates to** `mActive`**?**

* **Activities only use** `mAdded` **when passing selected callbacks down to its fragments**

* **Actvities use** `mActive` **as they move through their major lifecycle callbacks**

#### fragmentManager.moveToState
The `fragmentManager.moveToState()` method is an important method to understand because it handles all fragment state changes.

**Fragment States**
```java
    // from Fragment

    static final int INITIALIZING = 0;     // Not yet created.
    static final int CREATED = 1;          // Created.
    static final int ACTIVITY_CREATED = 2; // The activity has finished its creation.
    static final int STOPPED = 3;          // Fully created, not started.
    static final int STARTED = 4;          // Created and started, not resumed.
    static final int RESUMED = 5;          // Created started and resumed.
```

Any `FragmentTransaction` action, such as `add`, `remove`, `detach`, etc., eventually calls this method to get the fragment into the correct state.

Below are two method signatures that will be covered:

1. `void moveToState(int newState, boolean always)`
    * This method attempts to move all fragments in `mActive` to `newState`.
2. `void moveToState(Fragment f, int newState, int transit, int transitionStyle, boolean keepActive)`
    * Base method that all other `moveToState` method signatures eventually call.
    * Handles all fragment state changes and performs the following:
        * ensures state changes are valid and disallows invalid state changes.
        * ensures that state changes proceed through any intermediary states if necessary
        * performs any operations that are associated with changes in state.  E.g., creating view hierarchies and calling lifecycle callback methods.

Here's the `moveToState()` method that does not pass in a specific fragment.

In `FragmentManagerImpl`:

```java
    // always is an override flag that forces execution if mCurState == newState.
    // usually false is passed in.
    void moveToState(int newState, boolean always) {
        moveToState(newState, 0, 0, always);
    }

    void moveToState(int newState, int transit, int transitStyle, boolean always) {
        ...
        // Call moveToState with all parameters on all fragments in the activity
        for (int i = 0; i < mActive.size(); i++) {
            Fragment f = mActive.get(i);

            if (f != null) {
                // Last parameter specifies  whether the
                // fragment should be kept in the mActive list.
                moveToState(f, newState, transit, transitStyle, false);
                ...
            }
        }
        ...
    }
```

This method is used by the host activity to bring all of its fragments to the correct state as the activity goes through its own lifecycle.  This is important when an activity's state is being restored by the operating system.

In `FragmentActivity`:

```java
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        ...
        super.onCreate(savedInstanceState);
        ...
        if (savedInstanceState != null) {
            Parcelable p = savedInstanceState.getParcelable(FRAGMENTS_TAG);

            // restoreAllState() looks at the saved instance state and recreates
            // the data in the FragmentManager.
            //
            // Notable Fragment lists in the FragmentManager that it restores are:
            // mAdded
            // mActive
            mFragments.restoreAllState(p, nc != null ? nc.fragments : null);
        }
        // Puts all fragments into the CREATE state
        mFragments.dispatchCreate();
    }

    @Override
    protected void onStart() {
        ...
        if (!mCreated) {
            mCreated = true;
            mFragments.dispatchActivityCreated();
        }
        ...
        mFragments.dispatchStart();
        ...
    }
```

And the corresponding `FragmentManager` calls, where you can see the call to `moveToState()`:

```java
    public void dispatchCreate() {
        mStateSaved = false;

        // This moves all fragments in mActive to the CREATED state
        moveToState(Fragment.CREATED, false);
    }

    public void dispatchActivityCreated() {
        mStateSaved = false;
        moveToState(Fragment.ACTIVITY_CREATED, false);
    }

    public void dispatchStart() {
        mStateSaved = false;
        moveToState(Fragment.STARTED, false);
    }
```

#### Is it safe to reuse a fragment from the backstack?

**UNDER PROGRESS**
