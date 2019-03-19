MobX defines your application using 4 aspects
## State
This is basically the database entries for all of your variables
## Derivations
These are instantiations of the database entries and are automatically updated when the state is
@observable is put in front of everything that is an instantiation
## Actions
Actions are how you interact with the object, MobX forces all actions to affect the state rather than individual derivations
## Reactions
Reactions are triggers that are called by the state.
@computed is used to denote a reaction

# Questions
 constructor() {
        mobx.autorun(() => console.log(this.report)); //why is this in the constructor, is this run when a derivation is created or when the object is altered
    }
todo.task = prompt('Task name', todo.task) || todo.task; //does prompt do anything special to allow this behaviour, does this work because prompt can return null