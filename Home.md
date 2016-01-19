WIP Notes

Collision detection: only check the bottom gem (i.e. done!)

Do player y-increment every update. Player gem should only move down if there's somewhere for it to move to. If the grid is stable then the player has hit bottom (once move timer TBD has expired) already, so undo y-increment.