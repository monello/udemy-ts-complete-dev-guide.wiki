### Notes
For now, see the comments in this [commit](https://github.com/monello/udemy-ts-complete-dev-guide/commit/caf2a28ea13c3d0578a4a90dbccc8d6002401463)

### Additional Notes

* Enums follow near-identical syntax rules as normal objects
* Creates an object with the same keys and values when compiled from TS to JS
* Primary goal is to signal to other engineers that these values are all closely related
* Use whenever we have a small fixed set of values that are all closely related and known at compile time.
    * This means we have to know these values when coding, we cannot programmatically alter these values the way we can with normal objects.

