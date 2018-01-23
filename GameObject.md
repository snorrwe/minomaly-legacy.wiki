# GameObject

### void addChild(GameObject& child);

Adds _child_ as a child of the GameObject, updating its Transform.

_Note: this invalidates existing references to the old transform of the child_

### void removeChild(GameObject& child);

Remove _child_ from the GameObject's hierarchy. 