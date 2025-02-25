1. We use Java like its C#.
2. Singletons have a wild format.
3. Exception is if the constructor does something non-Singleton.
4. Enums.
5. Irongoon.java should be completely event focused and only contain high level logic pertaining to event flow.
6. Specific event logic should be elsewhere.
7. Use interfaces smartly, not excessively.
8. Remember the mod is small-scale, small-scale things are much easier to refactor if needed.
9. 100 developers could add a randomizer each with few conflicts.
10. Navigating and debugging dictates naming, not length or logical sense.