# Sea Wolf II TERSE Architecture

[Project README](../README.md) · [Annotated Z80 source](../src/seawolf2.asm)

## Scope

This document describes the resident runtime and compiled threads in the 1978 Sea Wolf II ROM. The labels in the annotated assembly identify execution roles; they are not a recovered original source dictionary. Counts describe this ROM's identified execution entries, not the full TERSE language or host development vocabulary.

Sea Wolf II belongs to the direct-threaded family of DNA TERSE implementations. Later DNA systems also use indexed execution tokens (for example Extra Bases and Space Zap), so direct threading is a property of this target rather than a universal definition of TERSE. Earlier DNA Intel 8080 game-command interpreters and the Astrocade BIOS service interpreter are distinct execution architectures. The register and operand conventions below apply to Sea Wolf II; similarity to later runtimes does not establish binary or cross-compiler compatibility.

## Execution model

Sea Wolf II uses a direct-threaded TERSE runtime. A threaded execution cell is a
little-endian native Z80 address. `TERSE_DISPATCH` reads that address through
`BC`, advances `BC` to the next cell, and jumps directly to the selected kernel
or application word. This is the game's foreground control architecture, not a
small isolated script engine.

The identified ROM inventory comprises 11 thread-dispatchable kernel entries, 21 native
application entries, and six threaded programs: the initial thread, the
nested initialization thread, the control thread, and three localized GAME
OVER threads. Every execution cell and 16-bit inline operand is expressed as a
labeled `DW`. The only TERSE bytes retained as `DB` are the five three-byte
Y/X/size operand groups consumed by `TERSE_DRAW_TEXT_INLINE`.

```mermaid
flowchart TD
    cell["BC points to the next execution cell"] --> dispatch["TERSE_DISPATCH"]
    dispatch --> word["Kernel or native word"]
    word -->|JP through IY| dispatch
    word -->|RST 08h| enter["TERSE_COLON_ENTRY"]
    enter --> nested["Nested inline thread"]
    nested -->|TERSE_RETURN| dispatch
```

## Register model and dispatch ABI

| Register/address | TERSE ownership |
| --- | --- |
| `BC` | Threaded instruction pointer; points to the next execution cell or the current word's inline operand |
| `SP=$C3E2` | Downward-growing 16-bit TERSE data stack; also the balanced native Z80 call/push stack |
| `IX=$C400` | Downward-growing control stack for nested-thread return IPs and `BEGIN` loop addresses |
| `IY=$0043` | Native-word continuation, normally `TERSE_DISPATCH` |
| `RST $08` | Enter a nested inline thread through `TERSE_COLON_ENTRY` |

`TERSE_COLON_ENTRY` receives control through `RST $08`. The RST instruction
pushes the address of the inline thread on SP; `TERSE_COLON_ENTRY` immediately
pops that address into `BC`, so the TERSE data-stack depth is unchanged. The
caller's previous `BC` is saved as a two-byte IX control cell. `TERSE_RETURN` restores
that saved IP and removes the IX cell.

Native application words enter after the dispatcher has advanced `BC` past
their execution cell. A normal word returns with `JP (IY)`. The source emits
the same tail instruction inside compact kernel words as:

```asm
DW      TERSE_DISPATCH_OPCODE   ; bytes FD E9 = JP (IY)
```

The application-word contract is:

- Preserve the advanced `BC` threaded IP, IX control state, IY continuation,
  and entry SP depth.
- Treat `A`, flags, `DE`, and `HL` as scratch. The dispatcher itself destroys
  `A` and `HL` while fetching the next execution address.
- Save and restore `BC` before using it as native workspace.
- Restore `IY` after using it as an object pointer or explicit continuation.
- Balance every native `CALL`, `PUSH`, and local data allocation before
  dispatch resumes.

`PULSE_COIN_COUNTER` and `CLEAR_GAME_STATE_AND_PLAYFIELD` deliberately accept
either the TERSE dispatcher or a native continuation in `IY`.
`START_SELECTION_AND_PROMPTS` temporarily saves `$0043` and uses an internal
continuation while polling the coin counter. Interactive service mode sets IY
to `$0277` before entering the common clear routine. The diagnostic
`JP (IY)` at the end of the walking-bit test is also a native descriptor
continuation, not a TERSE return.

## Kernel control entries

| Address | Source label | Function |
| ---: | --- | --- |
| `$0008` | `TERSE_COLON_ENTRY` | Save caller BC on IX and enter the inline thread following `RST $08` |
| `$0043` | `TERSE_DISPATCH` | Fetch a little-endian execution address through BC and jump to it |

## Kernel words and inline formats

Stack effects describe 16-bit TERSE data cells. `control:` describes IX cells.
Every 16-bit inline value is little-endian.

| Address | Source label | Stack effect | Inline bytes | Operation |
| ---: | --- | --- | --- | --- |
| `$0039` | `TERSE_RETURN` | `( control: return -- )` | None | Restore the caller's threaded IP from IX |
| `$004A` | `TERSE_INLINE_BFETCH` | `( -- byte )` | `address16` | Read and zero-extend one byte through the inline address |
| `$0052` | `TERSE_BFETCH` | `( address -- byte )` | None | Read and zero-extend one byte through a stacked address |
| `$0059` | `TERSE_BSTORE` | `( value address -- )` | None | Store the low byte of `value` at `address` |
| `$005E` | `TERSE_BEGIN` | `( control: -- begin )` | None | Save the address of the current `BEGIN` execution cell |
| `$006E` | `TERSE_END` | `( flag -- ) ( control: begin -- )` | None | End the loop when true; repeat at `BEGIN` when false |
| `$0081` | `TERSE_CONST_FFFF` | `( -- $FFFF )` | None | Push the constant used by the sole caller to store an active `$FF` state byte |
| `$0087` | `TERSE_LIT` | `( -- value )` | `value16` | Push a 16-bit literal |
| `$0090` | `TERSE_BYTE_NOT` | `( value -- value' )` | None | Complement only the low byte; preserve the high byte |
| `$0097` | `TERSE_ZERO_BRANCH` | `( flag -- )` | `target16` | Branch to `target` when zero; otherwise skip it |
| `$00A8` | `TERSE_BRANCH` | `( -- )` | `target16` | Unconditional branch |

`TERSE_END` behaves consistently with the documented TERSE definition of `END`: terminate a
`BEGIN ... END` loop when the consumed flag is true and repeat when it is
false. The earlier label `UNTIL` described similar Forth behavior but was not
the documented TERSE loop-closing name. The original source spelling for this ROM entry is not established.

`TERSE_CONST_FFFF` is named for proven behavior rather than an assumed source
word. Its only caller passes `$FFFF` to `B!`, which stores `$FF` in
`PATROL_COMPLETE_FLAG`. Its use establishes a byte mask/state value, not a source-level `TRUE` definition. Later glossary flag conventions do not determine the naming of this 1978 entry.
Likewise, `TERSE_COLON_ENTRY` avoids confusion with the standard glossary word
`ENTER`, which creates a dictionary entry and is unrelated to the `RST $08`
runtime. `TERSE_RETURN` is likewise a descriptive runtime label: it restores a
nested threaded instruction pointer, but does not claim that `RETURN` was the
original TERSE source spelling.

`TERSE_BFETCH` is a complete resident word but no Sea Wolf II thread references
it. All five byte reads in the control thread use `TERSE_INLINE_BFETCH`.

## Native application words

All identified application entries have net TERSE data-stack effect `( -- )`. The text word is
the only application word with inline operands; it consumes
`text16, y8, x8, size8`, advances `BC` by five bytes, and preserves that
advanced IP across the native renderer call.

| Address | Source label | Threaded role |
| ---: | --- | --- |
| `$0302` | `CLEAR_RAM_AND_LOWER_VIDEO` | Cold-start RAM and lower-screen clear |
| `$0321` | `INITIALIZE_MACHINE` | IM 2, raster schedule, moving-boundary, and target-sequence setup |
| `$0365` | `INITIALIZE_MAIN_STATE` | Native prelude followed by the nested initialization thread |
| `$0385` | `RESET_RUNTIME_STATE` | Per-game state and playfield reset |
| `$0397` | `CLEAR_GAME_STATE_AND_PLAYFIELD` | Shared reset body; TERSE or native-IY continuation |
| `$03F6` | `START_SELECTION_AND_PROMPTS` | Attract prompts, credit pricing, and start-button selection |
| `$0544` | `CONTROL_THREAD_WORD` | Composite word entering the control thread at `$0545` |
| `$0593` | `FINALIZE_SCORES_AND_DRAW_GAME_OVER` | Final-score/high-score resolution plus localized nested text thread |
| `$0613` | `PROCESS_SHIP_HIT` | Consume target hit events, score, lamps, overlays, and bonuses |
| `$0711` | `REFRESH_DIRTY_PLAYER_SCORES` | Redraw changed station scores |
| `$0735` | `CHECK_PATROL_END_OR_EXTENDED_PLAY` | Award extension or drain torpedoes and end the patrol |
| `$07C4` | `UPDATE_GAME_TIME_DISPLAY` | Redraw the BCD clock and service station reloads |
| `$08A7` | `ACTIVATE_TARGET_LANES` | Populate the two surface-target lanes |
| `$09C1` | `POLL_TORPEDO_FIRE` | Poll both stations and allocate fire-edge torpedoes |
| `$0ACB` | `UPDATE_SONAR_SEQUENCE` | Advance the alternating sonar cadence |
| `$0AF4` | `ERASE_EXPIRED_HIT_SCORES` | Retire hit-score overlays and redraw timed bonus panels |
| `$0BDF` | `INITIALIZE_OBJECT_POOLS` | Seed attract-mode target and torpedo records |
| `$0C1A` | `UPDATE_NEW_HIGH_SCORE_MESSAGE` | Blink the localized congratulations message |
| `$0C56` | `PULSE_COIN_COUNTER` | Consume queued coins, pulse the counter, and add credits |
| `$0C6E` | `TERSE_DRAW_TEXT_INLINE` | Consume five inline bytes and call the selected text renderer |
| `$0C99` | `DRAW_HIGH_SCORE_WORD` | TERSE wrapper around the native high-score renderer |

`INITIALIZE_MAIN_STATE`, `CONTROL_THREAD_WORD`, and
`FINALIZE_SCORES_AND_DRAW_GAME_OVER` are composite native words. Each performs
native work and uses `RST $08` to enter a nested inline thread; the matching
`TERSE_RETURN` restores its caller's BC.

## Initial thread `$02F0-$0301`

The first two cells execute once. The game-cycle cells then loop forever.
Cold-start RAM clearing makes the first pass through game-over finalization a
harmless zero-score pass.

| Cell | Word or operand | Control effect |
| ---: | --- | --- |
| `$02F0` | `CLEAR_RAM_AND_LOWER_VIDEO` | Clear all work RAM and the lower status/video area |
| `$02F2` | `INITIALIZE_MACHINE` | Initialize interrupts, schedules, and target sequencing |
| `$02F4` | `FINALIZE_SCORES_AND_DRAW_GAME_OVER` | Start `INITIAL_GAME_LOOP`; close the preceding patrol |
| `$02F6` | `INITIALIZE_MAIN_STATE` | Clear top-level state and run nested initialization |
| `$02F8` | `START_SELECTION_AND_PROMPTS` | Wait for a valid credited start |
| `$02FA` | `RESET_RUNTIME_STATE` | Prepare the selected one- or two-player patrol |
| `$02FC` | `CONTROL_THREAD_WORD` | Run the patrol/control loop to completion |
| `$02FE` | `TERSE_BRANCH` | Consume the target at `$0300` |
| `$0300` | `INITIAL_GAME_LOOP` | Branch back to `$02F4` |

## Nested initialization thread `$036F-$0384`

`INITIALIZE_MAIN_STATE` enters this thread after clearing active-player and
sound-orientation state.

| Cell/range | Word or operand | Effect |
| ---: | --- | --- |
| `$036F` | `CLEAR_GAME_STATE_AND_PLAYFIELD` | Clear gameplay state and draw station status |
| `$0371` | `TERSE_DRAW_TEXT_INLINE` | Draw the HIGH SCORE label |
| `$0373-$0377` | `TEXT_HIGH_SCORE`, `$02,$4A,$00` | Text pointer, Y, X, normal-size flag |
| `$0378` | `DRAW_HIGH_SCORE_WORD` | Draw the stored packed-BCD high score |
| `$037A` | `TERSE_DRAW_TEXT_INLINE` | Draw the SEA WOLF II title |
| `$037C-$0380` | `TEXT_SEAWOLF_II`, `$48,$3E,$00` | Text pointer, Y, X, normal-size flag |
| `$0381` | `CONTROL_THREAD_WORD` | Run the no-player attract/control loop until credit arrival |
| `$0383` | `TERSE_RETURN` | Restore the outer initial-thread IP |

## Control thread `$0545-$0592`

`CONTROL_THREAD_WORD` enters at `$0545`. `TERSE_BEGIN` and `TERSE_END`
define one balanced loop. Every branch converges at `control_continue` before
the exit flag is tested.

```mermaid
flowchart TD
    begin["TERSE_BEGIN"] --> patrol{"Patrol complete?"}
    patrol -->|Yes| finish["Check patrol end or extension"]
    patrol -->|No| players{"Active player?"}
    finish --> players
    players -->|Yes| play["Hits, scores, sonar, and fire"]
    players -->|No| attract["Objects, high score, and credits"]
    play --> tail["Coin pulse and exit-flag fetch"]
    attract --> tail
    tail -->|Zero| begin
    tail -->|Nonzero| ret["TERSE_RETURN"]
```

| Path | Condition and execution sequence |
| --- | --- |
| Patrol transition | If `PATROL_COMPLETE_FLAG` is nonzero, run `CHECK_PATROL_END_OR_EXTENDED_PLAY` |
| Active play | If `ACTIVE_PLAYER_COUNT` is nonzero, erase expired overlays, process hits, refresh scores, and advance sonar |
| Active patrol | If the low-byte complement of `PATROL_COMPLETE_FLAG` is nonzero, update the clock/reloads, activate targets, and poll fire |
| No player | Initialize attract-mode object pools, blink the new-high-score message, and test `CREDIT_COUNT` |
| Credit arrival | Push `$FFFF` and the address of `PATROL_COMPLETE_FLAG`, then store its low byte through `TERSE_BSTORE` |
| Common tail | Pulse the coin counter, fetch `CONTROL_LOOP_EXIT_FLAG`, and repeat through `TERSE_END` while it is zero |
| Exit | `TERSE_RETURN` restores the caller's threaded IP |

The exact control-transfer cells are:

| Cell/range | TERSE operation |
| ---: | --- |
| `$0545` | `TERSE_BEGIN` |
| `$0547-$054E` | Fetch patrol-complete flag; zero-branch to `$0551` |
| `$054F` | `CHECK_PATROL_END_OR_EXTENDED_PLAY` |
| `$0551-$0558` | Fetch active-player count; zero-branch to `$0575` |
| `$0559-$055F` | Four active-play maintenance words |
| `$0561-$056A` | Fetch patrol-complete flag, low-byte NOT, zero-branch to `$0589` |
| `$056B-$0574` | Clock/reload, target, fire words; branch to `$0589` |
| `$0575-$0580` | Attract-pool/high-score words; fetch credits; zero-branch to `$0589` |
| `$0581-$0588` | `CONST_FFFF`, `LIT PATROL_COMPLETE_FLAG`, `BSTORE` |
| `$0589-$0592` | Coin pulse, exit-flag fetch, `END`, `RETURN` |

## Localized GAME OVER threads

The final-score word selects one of three `RST $08` sites. Each nested thread
has the same shape and differs only in the text pointer.

| Language | Thread | Text pointer | Y/X/size operands | Return |
| --- | ---: | ---: | ---: | ---: |
| English | `$05F2` | `$05F4` → `TEXT_GAME_OVER_EN` | `$05F6-$05F8`: `$B4,$2C,$FF` | `$05F9` |
| German | `$0600` | `$0602` → `TEXT_GAME_OVER_DE` | `$0604-$0606`: `$B4,$2C,$FF` | `$0607` |
| French | `$060A` | `$060C` → `TEXT_GAME_OVER_FR` | `$060E-$0610`: `$B4,$2C,$FF` | `$0611` |

Each thread executes `TERSE_DRAW_TEXT_INLINE`, consumes a five-byte inline
text record, and executes `TERSE_RETURN` to restore the outer initial-thread
IP. The native final-score word does not resume after `RST $08`.

## Stack depths from static control-flow analysis

The maximum TERSE data-stack depth is **two 16-bit cells**. The no-player
credit path reaches it with:

```text
TERSE_CONST_FFFF -> one cell
TERSE_LIT   -> two cells, SP=$C3DE
TERSE_BSTORE -> zero cells
```

Every flag fetch is consumed by the following branch, so no other control path
exceeds one cell. The stacked-address `TERSE_BFETCH` word is unused.

The maximum IX control-stack depth is **three 16-bit cells**. It occurs during
the initialization thread's nested control loop:

| Operation | IX after allocation | Live control cells |
| --- | ---: | ---: |
| `INITIALIZE_MAIN_STATE` → `TERSE_COLON_ENTRY` | `$C3FE` | Outer initial-thread return |
| `CONTROL_THREAD_WORD` → `TERSE_COLON_ENTRY` | `$C3FC` | Initialization-thread return |
| `TERSE_BEGIN` | `$C3FA` | Control-loop begin address |

`TERSE_END` removes the loop cell on every iteration before either repeating
or exiting. The control thread's `TERSE_RETURN` then removes its nested return,
and the initialization thread's `TERSE_RETURN` removes the outer return. A
top-level control loop reaches two IX cells; a localized GAME OVER thread
reaches one.

These figures are TERSE language-stack depths. Native Z80 calls and interrupts
use the same hardware SP for balanced return addresses and register frames, but
they do not leave data cells live across dispatch.

## Foreground and interrupt interaction

The primary video interrupt saves `AF`, `BC`, `DE`, `HL`, `IX`, and `IY` before
running frame service. The alternate raster interrupt touches only `AF` and
`HL` and saves both. Each path restores the interrupted SP exactly. The primary
handler enables the five lightweight raster interrupts to nest only after its
initial schedule call has returned; TERSE's BC, IX, and IY state therefore
survives every interrupt boundary.

| State class | Foreground TERSE/native words | Frame/raster interrupt |
| --- | --- | --- |
| Object records `$C000-$C1C1` | Allocate records, consume hit events, score, and create torpedoes | Schedule motion, draw/erase, collide, set hit events, and retire records |
| Sound/timing `$C1CB-$C1DA` | Load reload, bonus, torpedo, sonar, hit, dive, and coin timers | Pack output ports and decay every nonzero timer once per frame |
| Game clock `$C1DB` | Read and render; set patrol-complete state at zero | Decrement packed BCD once per second |
| Coin queue `$C207` | Consume events, pulse the mechanical counter, and increment credits | Debounce the coin input and enqueue rising edges |
| Raster state `$C1FC-$C221` | Initialize schedule and motion records | Own schedule cursor, colors, vectors, scanlines, and moving-boundary updates |
| TERSE control state | Own BC, IX, IY and persistent data cells | Preserve all live TERSE registers; use SP only for balanced interrupt frames |

The current static ROM inventory accounts for five `RST $08` entry sites, six threaded programs, 11 kernel entries and 21 application entries.
