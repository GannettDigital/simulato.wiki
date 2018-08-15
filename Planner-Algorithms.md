## Forward State Space Search

### Overview
* Progresses forward throughout the state space

### Pros
* Always finds the optimal path
* Guarenteed solution
* Simple to implement

### Cons
* Very slow (essentially unusable) for large state spaces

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

## Forward State Space Search With Options

### Overview
* Progresses forward throughout the state space
* Produce a specific set of plans based on options

Pros
* Good for small state spaces
* Can generate tests easily for different coverage criteria
    * Example: Create all plans of length 5 or less
* Guarenteed solution

Cons
* Very slow (essentially unusable) for large state spaces

## Random

### Overview
* Randomly generate plans

### Pros
* Extremely simple
* Produce many different paths through the system

### Cons
* May not meet coverage criteria
* No guarenteed solution

## Random With Options

### Overview
* Randomly generate plans according to a set of options

### Pros
* Simple
* Produces many different paths through the system
* Directed by options
    * Example: Length, tags, other metadata

### Cons
* May not meet coverage criteria
* No guarenteed solution

## Offline Replanning With Options

### Overview
* Create new plans based on existing plans
* Currently referred to by the misnomer "longer tests algorithm"

### Pros
* Produce "better" plans now that knowledge has been gained about the system under test
* Achieve a complex set of goals more easily
    * Example: Simplify existing plans, produce plans for less stringent coverage criteria

### Cons
* Requires test plans to have already been generated
* Depending on options, a solution may not be guarenteed (think harder about if this is true)
* Can get very complex depending on supported options






