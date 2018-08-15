## Forward State Space Seach With New Action Heuristic

### Overview
* This is the currently used algorithm for all planning
* Progresses forward throughout the state space
* Uses heuristic prioritizes nodes that have **new** actions

### Pros
* Can be a lot faster than regular search
* Guarenteed solution
* Does very well for systems that have new actions that chain together

### Cons
* Very slow if new actions do not chain together
* Simply reverts back to slow searching when can't find anything new
* Does not find the optimal path

## Forward State Space Search

### Overview
* Progresses forward throughout the state space

### Pros
* Always finds the optimal path
* Guarenteed solution
* Simple to implement

### Cons
* Very slow (essentially unusable) for large state spaces

## Forward State Space Search With Options

### Overview
* Progresses forward throughout the state space
* Produce a specific set of plans based on options

Pros
* Good for small state spaces
* Can generate tests easily for different coverage criteria
    * Example: Create all plans of length 5 or less

Cons
* Very slow (essentially unusable) for large state spaces






