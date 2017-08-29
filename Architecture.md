### Angular app architecture

TODO

### Editing of data

TODO

There are several types of edits possible in the editor and all edits are then saved as separate edit steps in the edit history. After each change, this edit history is synced with the browser’s localStorage so all edits are saved and accessible after the user returns.

Edit steps types are:
- 3 different edit types for adding/removing/changing of tags
- Changing the ordering of route’s members
- Adding of node elements
- Modifying of node's geometry
- Adding of new routes
- Toggling of node's membership in a route
- Creating of route_master relation