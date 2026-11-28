# A socket you can empty

A battery gives the player a reversible experiment. If filling a socket changes the reactor, emptying it should tell them something too. The four-disc puzzle starts with a similar design question, but the evidence for the two mechanisms is different.

## What the scene connects

Two saved level scenes each contain three batteries with XR grab components. In each scene the three socket listeners reference the same reactor, and that reactor references the three socket interactors and the heart effect. This establishes the path from an interaction event to feedback without playing the scene.

1. A socket selects or releases a grabbable object. Either event asks the reactor to update.
2. The reactor walks its assigned sockets and counts those with a selection. The listener checks the object’s grab component. Battery identity is not checked by that listener.
3. The heart effect uses the count to adjust pulse speed and intensity. Filling the last available socket raises a full-charge event. Removing an object from a full set raises a power-loss event.

For example, removing one battery from three occupied sockets gives an expected count of two on the next recount. That is a reading of the logic. The timing of the XR callbacks and the visible transition still need a Play Mode test.

## A second kind of socket

In the prototype room, a different socket checks the selected object’s name against the expected energy module. It sends a one-time opening signal to an assigned door. The door’s movement code ignores further requests while moving or open. An optional keyboard shortcut bypasses the socket, so a door opened from the keyboard would establish only part of the interaction.

## The proposed disc rule

Four marked discs each have a target orientation. In the design, two players who arrive at the same arrangement by different routes should unlock the same reward. An extra turn followed by its reversal should leave the answer unchanged.

One level contains four circuit pieces. Each has a transform, a mesh, a renderer and a collider. Those components give the pieces a position, a surface and a collision shape. The inspected gameplay scripts did not establish a rotation validator, angular tolerance or reward connection for the discs. Before calling this puzzle playable, try a correct arrangement reached in two orders, a near miss across the zero-degree boundary and a disc moved away just before the final check. Record both the disc positions and the reward response.

[Back to Karmen VR](../README.md)
