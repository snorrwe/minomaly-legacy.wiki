# GameObject

### void addChild(GameObject& child);

Adds _child_ as a child of the GameObject, updating its Transform.

_Note: this invalidates existing references to the old transform of the child_

### void removeChild(GameObject& child);

Remove _child_ from the GameObject's hierarchy. 

### TransformRef& getTransform();

Returns the GameObject's Transform.

### template <typename TComponent> TComponent* addComponent();

Adds a component of type TComponent to the GameObject.
Returns a pointer to the created component.

### template <typename TComponent> TComponent* getComponent() const;

Finds a component of type TComponent and returns a pointer to it.
Returns _nullptr_ if no such component was found.

### GameObject* getParent();

Returns the parent of the GameObject if any, or _nullptr_.