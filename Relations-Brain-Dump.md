# Relations

Relations link 1 or 2 endpoints.
- 1 for peer relation, 2 in all other cases.

An Endpoint is (application, interface, role) where role is (provider, requirer, peer).
- relations are between applications, not units.

Relations have life (Alive, Dying, Dead).

# RelationUnit

RelationUnit describes a single unit in the context of a relation.

- (relation, unit, endpoint)
- RelationUnit enters scope (via EnterScope)
- does nothing if unit has already entered it's scope for the relation
- otherwise, sets the initial relation settings for the unit
- special handling for subordinates
- EnterScope updates the `relationscopes` collection
- LeaveScope does the opposite
- A relation can't become Dead until all units have departed their relations

# Relation Settings

- each unit has its own settings in the relation
- they are set and updated using the relation-set tool
- they are retrieved using the relation-get tool
- relation-get can retrieve settings for the local unit and any remote
  unit on the other side of the relation
- if no unit is specified relation-get uses the "default" remote
  unit. This is the unit that caused the hook to fire.
- it is possible to get and set relation data outside of a relation
  hook if required

# Scope

A unit's relation scope is the group of units which are related to
that unit via a particular relation.

There are two scope types: "global" and "container" (unfortunate name
choice). Container scope refers to relations between subordinate and
principal units. Global scope is what's used for all other relations.

If the relation is globally scoped, the scope includes every unit for
every application in the relation.

If the relation is container scoped, there's a scope between each
principal-subordinate pair in a relation.

# Relation Hooks

# *-relation-joined

Fires whenever a new remote unit enters the relation. Only fired once
per remote unit.

Driven by watching the `relationscopes` collection.

# *-relation-changed

Fired once after each `-relation-joined` and then every time a unit in
the relation scopes writes new relation settings.

Driven by watching the `settings` collection for updates relevant to
the relation (using prefix match).

# *-relation-departed

Fired when the a remote unit is known to be leaving a relation. Once
it has fired there will be no more `-relation-changed` hooks fired due
to that remote unit.

Driven by watching the `relationscopes` collection.

# *-relation-broken

Fired when the relation is no longer valid. At this point it is known
that there are no more valid remote units. It is run after
`-relation-departed` has been run for every remote unit.

It is fired even if there were never any remote units.

# Cross Model Relations

XXX
