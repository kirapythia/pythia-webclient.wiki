## Modules

Modules wrap a single piece of functionality. Modules are located in `src/component` folder. A module normally contains following files. 

### Component
A React component with as little logic than possible. Components should be stateless functional components connected to the global state with react-redux when needed. If component needs to be unit tested both connected and unconnected components should be exported.

### Ducks
A Redux "ducks" file containing action creators and reducer. Actions should be synchronous and be created with redux-actons' createAction function. All business logic should be in reducers. Side-effects are handled with redux-loop.

### Model
Utility functions needed only by this module should be located here.

### index.js
Module API. Exports everything the outside world needs to use from this module. 
## Common files

### Components
Common components are located in `src/components/common`. These are general components without too much logic.

### Utilities
Common utility functions are located in `src/utils`

### Constants 
Common constants are located in `src/constants`.

### Other
All functionality without components are located in `src` root in corresponding subfolders.

