## Forward State Space Seach With New Action Heuristic

### Overview
* This is the currently used algorithm for all planning
* Progresses forward throughout the search space
* Uses heuristic prioritizes nodes that have **new** actions

### Pros
* A lot faster than regular search
* Does very well for systems that have new actions that chain together

### Cons
* Very slow if new actions do not chain together
* Simply reverts back to slow searching when can't find anything new


