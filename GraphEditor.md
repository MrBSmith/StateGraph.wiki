The StateGraph is a editor that manage and edit [State](State) transitions in the (StateMachine)[StateMachine] without writing code.

<br>

There is two types of transitions you can create and edit: **connexions** and **standalone triggers**.
Whenever the prerequisites of the transition are fulfilled, the (StateMachine)[StateMachine] will automatically change its state accordingly.

**Connexions** consists of a link between two [States](State) with an arrow to indicate the direction of the connexion.
The connexion connects a **Form** [State](State) to a **To** [State](State). 
**Connexions conditions & events are checked only when the (StateMachine)[StateMachine]'s current_state is the *From* [States](State) of the connexion.**
If the current prerequisites are fullfiled
