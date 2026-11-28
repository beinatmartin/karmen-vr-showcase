# Karmen VR

*A machine waiting to wake up.*

**What changes when a puzzle is something you can reach for?**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" alt="Concept illustration of a silent reactor seen through a break in the facility wall." width="820">
</picture>

## 01 — Enter the facility

You enter a damaged research facility. Somewhere inside is Karmen, a fictional companion. The escape room begins with a small question: what still has power? The plan is for each battery you recover to bring her a little closer to waking up.

## 02 — A puzzle you can touch

Start with one battery and an empty socket. In two Unity scenes, three grabbable batteries sit alongside three reactor sockets. When a socket selects or releases a grabbable object, the reactor counts the occupied sockets again. That count sets the pace and brightness of a pulse in the reactor’s heart.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.svg">
  <img src="assets/architecture-light.svg" alt="Interaction schematic. Inserting or removing an object triggers a fresh count of occupied sockets, which drives the heart pulse." width="560">
</picture>

Taking a battery back out matters as much as putting it in. It gives the player a way to ask the room what the battery did. The wiring is visible in the saved scenes. How clearly the pulse answers that question in a headset still needs testing.

## 03 — State over sequence

Imagine turning one disc too far, then turning it back. If all four discs now face their targets, should the extra turn matter? In the proposed puzzle, the final arrangement is the answer. One level contains four circuit pieces with colliders. An orientation check and a reward trigger for the discs remain unverified.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/puzzle-dark.svg">
  <img src="assets/puzzle-light.svg" alt="Design sketch of four marked discs. Each has its own target orientation." width="560">
</picture>

[Read the puzzle study, from socket events to the proposed disc rule.](case-studies/puzzle-engineering.md)

## 04 — Three batteries, one story

The intended rhythm is to solve a puzzle, carry its battery back and notice a change in Karmen. The reactor logic distinguishes a full bank of occupied sockets from one that has lost an object. Connecting three puzzle rewards to stages of the companion’s recovery remains work for the story.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/progression-dark.svg">
  <img src="assets/progression-light.svg" alt="Story sketch. Three battery recoveries lead towards the companion waking up." width="560">
</picture>

## 05 — Built for presence

The project uses Unity 6.3. Its package manifest includes OpenXR, XR Interaction Toolkit, Input System and Universal Render Pipeline. The grab and socket components can be traced into the scenes. Quest 2 is the target headset; reach, tracking and frame timing still need a device session.

[Read the spatial study on reach, feedback and what to capture in the headset.](case-studies/spatial-experience.md)

## 06 — A world in Basque

I want someone trying their first escape room to hear a hint in Basque and feel at home. Instructions, dialogue and hints are intended to be in Basque. Some development messages already use the language. A player-facing language review needs a playable route through the rooms.

## 07 — What is implemented, what remains

- **In the saved prototype:** a separate socket checks for an energy module and signals a door to open. A companion prefab has a controller for visual states. The gameplay described here is local to Unity.
- **Still to build or corroborate:** the disc solution, the rewards linking all three puzzles and the companion’s recovery from start to finish. Integration with Karmen Core remains a separate idea.
- **Still to test:** the interactions in Play Mode and a complete run on Quest 2. This review was based on source and scene inspection.

## 08 — Closing

The moment I want to keep is the pause after someone takes the battery out. They have a guess about how the room works, and something within reach lets them try it.

[Beñat Martín Ulanga · Portfolio](https://github.com/beinatmartin)

Independent by Design. Human by Purpose.
