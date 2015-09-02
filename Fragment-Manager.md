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
* `findFragmentByTag` searches through all fragments that are visible first, then looks through all other fragments, including those that are referenced by the backstack.

**_NOTE_**:
* I have not done a complete review of the Android framework to rule out any gotchas that may occur from following this approach.
* Hence, the "**_appears_**" caveat.  It might help to look at `FragmentPageAdapter` to see how this is handled, but I suspect that it probably does use the lookup function mentioned above.

See below for the [rationale behind the suggested approach](#rationale-behind-suggested-approach)

### Rationale behind suggested approach
Answering this question required getting answers to the questions listed below.  Questions below are best read in the order listed.

1. [What does findFragmentById do?](#fragment-lookup)
1. [What are the mAdded and mActive lists?](#madded-and-mactive-fragment-lists)

#### Fragment Lookup
First, it's important to understand what `fragmentManager.findFragmentByTag()` actually does.
1. `mAdded` and `mActive` are of type `ArrayList<Fragment>` and are member variables in `FragmentManager`.
1. Searches for a fragment with a matching tag in reverse order in member variable `mAdded`.
1. If no fragment is found it searches `mActive` in the same way.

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
