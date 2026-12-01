# 010: A smaller End Turn button

- **Date:** 2026-12-01
- **Status:** In progress
- **Area:** rendering, content

## The goal

Replace the wide "End Turn" button with a compact ">" button, and use the room it frees to make the card slots bigger, so card text is easier to read.

## What we did

- The End Turn button is now a 56×56 ">" at the right end of the divider. While the pointer rests on it, "End turn" appears to its left. The label, tooltip and size are in `AppData/GameBoard/GameBoard.json`.
- Slots grew from 130×182 to 150×210 and the gap between them from 18 to 12. The opponent's row moved down a little, and the hand rests two pixels from the window's edge when raised, so a raised hand barely covers the player's row.
- The prompt on the player's turn now says to press `>`.
- **Update:** the how-to prompts at the top of the board (`yourTurn`, `chooseSlot`, `chooseTarget`, `chooseAlly`) are now empty in `GameBoard.json`. The line still tells what happened (a hit, a block, whose turn it is, why a card cannot be cast).
- **Update:** with that space free the slots grew again, to 158×221 with a 10-pixel gap, and the raised hand rests on the window's edge.
- **Update:** the board's window opens at 1200×700 (`windowWidth` and `windowHeight` in `AppData/Game/Game.json`). The intros and title stay at 1000×700.
- The README at the root was rewritten to describe The Rogue.

## Decisions and trade-offs

- **The slots grew less than the free width allows.** Their height is limited by the board's 720 design pixels, and cards keep the frame's 5:7 shape.
- **A tooltip** gives the arrow its meaning. It is new text, `endTurnTip`, in the board's words.
- **"Instruction text" means the how-to prompts,** not the messages about what just happened. The messages about what just happened stay.
- **The hand cards stayed 100×140.** They are not part of this change.

## Pictures and attachments

![The board with larger slots and the ">" button with its tooltip](assets/010-a-smaller-end-turn-button/board.png)

The first picture is a test board drawn by a throwaway program. The second is the same board at 1200×700 after the update.

![The board at 1200x700 with bigger slots and no prompt line](assets/010-a-smaller-end-turn-button/board-1200x700.png)

## Verification

- All 48 tests passed. Published for `osx-arm64`, and a fresh copy (the executable and `AppData.pak` only) unpacked and started without an error.
- Not checked: clicking the button, a real match, and Windows.

## What's next

Larger hand cards, if the owner wants them.
