# Radar, RWR and flare outputs

The Logic Processor and Sequence Controller share these in-game inputs. Select them in the Logic Processor's **Input** node or the Sequence Controller's trigger picker. The warning signals require detection by a functioning receiver on the aircraft.

| Input | What it reports |
| --- | --- |
| RWR / Radar detected | 1 while the aircraft's radar warning receiver detects radar energy. |
| RWR / Radar lock warning | 1 while an incoming radar lock warning is fresh. A lock warning expires after two seconds without renewed detection. |
| RWR / Missile approach warning | 1 while Flyout's missile approach warning system reports an approach. |
| Radar / Mode (-1 none; 0–5) | The aircraft's own radar mode. −1 means no radar, 0 Off, 1 Bore, 2 Search, 3 HMD, 4 TWS and 5 STT. |
| Radar / STT target lock | 1 when the aircraft has an enabled radar in STT with a live locked target. |
| Radar mode / Off, Bore, Search, HMD, TWS, STT | Separate inputs for each exact mode. Each reports 1 only when an installed radar is in that mode. |

The RWR lock warning describes an incoming signal. The STT target lock describes your own radar's selected lock. Warnings and individual mode inputs use 0 when inactive. Use a threshold of **0.5** to trigger a sequence from one of these binary signals. See [Sequence Controller](Sequence-Controller).

## Flare outputs

Choose **Flares / All dispensers** or the **Flares / #part-ID** entry for an individual launcher. Both outputs call Flyout's release functions using the stock **Flare**, **Chaff** or **Both** selection and the launcher's remaining charges.

| Controller | How to send a pulse |
| --- | --- |
| Logic Processor | Raise the signal to at least 0.5. Lower it below 0.5 to arm the next pulse. |
| Sequence Controller | Use target value 1 in a step. Set a wait between successive pulse steps. Value 0 is idle. |

Use a **Blinker** for recurring logic pulses. Use separate timed steps in a sequence. If an all-dispenser and an individual command coincide in the same controller pass, that launcher receives one pulse.

## Example: a manual burst that stops automatically

Set up two aircraft axes called **Flare** (momentary) and **Flare Mode** (0 or 1). The graph below sends one pulse in mode 0 and a one-second series in mode 1. The IDs match the example wiring. When creating a new graph, use the IDs assigned by your editor.

| Gate and input | Source or setting |
| --- | --- |
| #0 Input | Flare |
| #1 Input | Flare Mode |
| #20 NOT / Input 1 | #1 OUT |
| #8 AND / Input 1, Input 2 | #0 OUT, #20 OUT |
| #21 Toggle / Trigger, Reset | #0 OUT, #13 OUT |
| #18 Delay / Input 1 | #21 OUT, initial value 0 |
| #17 Timer / Enable, Reset | #18 OUT, unconnected Reset with local value 0 |
| #13 OR / Input 1, Input 2 | #17 OUT, #20 OUT |
| #4 Blinker / Enable | #21 OUT |
| #10 AND / Input 1, Input 2 | #1 OUT, #4 OUT |
| #9 OR / Input 1, Input 2 | #8 OUT, #10 OUT |
| #3 Output / Input 1 | #9 OUT, bind the output to **Flares / All dispensers** |

Set **#17** to **1 second** and **#4** to **4 Hz** with **50% duty cycle**. With the processor running at **20 Hz**, a short tap in mode 1 produces four pulses. The delay feeds the series state back to the timer. At expiration the timer resets the toggle. Mode 0 also resets the toggle, and a second tap during the series cancels it.

For a pilot-triggered series, keep **#4 Enable** connected directly to **#21 OUT**. A separate enable path into the blinker can keep it running after the timer resets the toggle. See [Logic Processor](Logic-Processor#blinker).
