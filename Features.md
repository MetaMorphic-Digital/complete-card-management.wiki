Complete Card Management provides a large numbers of features for all users of the module.

## The Card HUD

Once a card or stack is on the canvas, you can right click them to bring up the Card HUD, just like any other placeable object on the canvas. 

<img width="340" height="340" alt="image" src="https://github.com/user-attachments/assets/5127a5d5-efbd-47d7-a030-94c99aebd115" />

<img width="340" height="340" alt="image" src="https://github.com/user-attachments/assets/d3c0780d-c091-40f3-95a6-2ad4348c813e" />

The controls on the left side handle the card's position:
* Elevation
* Bring to Front
* Send to Back
* Rotate (Left click to rotate clockwise, right click to rotate counterclockwise)

The controls on the right side control the card's state:
* Visibility (Hide from users without Observer permissions for the card)
* Lock (Prevent movement)
* Shuffle (Only available for decks)
* Flip (Change between front and back)

In addition, while a card stack is locked, dragging from the stack will pull cards from the top. This does not automatically draw them into other card stacks without use of the Allocate Card region behavior.

## Allocate Card Region

CCM adds a new type of region behavior — Allocate Card. It is recommended that this is used in conjunction with a region that is set to the "Always for Anyone" visibility.

<img width="481" height="534" alt="image" src="https://github.com/user-attachments/assets/d9707700-c821-49f2-8823-2025c307eb0f" />

Unlike other region types, this does not interact with tokens or the environment. Instead, it serves as a way to carve up the canvas into spaces associated with various decks, hands, and piles. In addition, the canvas can function as a "baseline" card region, with a new field in the "Ambience" tab of the Scene Configuration sheet.

<img width="538" height="92" alt="image" src="https://github.com/user-attachments/assets/59792807-2165-4679-b33c-54a3aa99113d" />
