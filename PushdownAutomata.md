Inherit from [StateMachine](StateMachine)

A [StateMachine](StateMachine) that possess a history, represented by a queue. 
You can navigate its history using the methods `go_to_previous_state()` and `go_to_next_state()`.

<br>

## Properties

`Array state_queue`

An array that contains the state history.

<br>

`int state_index`

The index the of the `current_state` in the `state_queue`.

<br>

`int state_queue_max_size`

Defines the max size of the `state_queue`.

<br>

## Methods

`void set_state(state)`

Override of the method of the `StateMachine` class.
Sets the state with the given one (either by State reference, or by name), then append it to the queue.

<br>

`void _append_state_to_queue(Object state)`

Append the given state at the end of the `state_queue` then update the `state_index`.

<br>

`void _print_queue()`

Prints the queue

<br>

`void go_to_queued_state_by_index(int id)`

Sets the state with the state at the `id` position of the queue.

<br>

`void go_to_previous_state()`

Sets the state to the previous one in the queue.

<br>

`void go_to_next_state()`

Sets the state to the next one in the queue





