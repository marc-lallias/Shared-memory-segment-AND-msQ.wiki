TECHNICAL

_

_____

CONSTRAINTS

_____

Each client is a process, and there should only be one executable, which means that the first player to start

must create shared resources (shm, msgq, semaphores).

[Video](https://vimeo.com/user97590543/review/333924508/9208451b10)
`<iframe src="https://vimeo.com/user97590543/review/333924508/9208451b10"></iframe>`

Similarly, when a player leaves the game, he/she must check if he/she is the last player on the board.

The last process to quit is responsible for cleaning all IPCs that were created by the first process.

The board must be stored in a shared memory segment (shm).

Each player can see the contents of the board, but it in order to change it, he/she must abide by the shared

resource and competitive access restraints (semaphores).

A player can only communicate with other players by msgQ.

You must implement some kind of team strategy.

On the board, a player can see if a square is empty or not.

In this case, it’s th number of the team that is available.

It is not possible to differentiate between two players of the same team.

You must display what’s happening on the board.

The interface must be done in text mode.

Only the first player (the one who creates the board) displays the content.
