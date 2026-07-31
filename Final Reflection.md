**Final Reflection**  
Juliana Torres-Espitia  
EEE 4775 \- Real-Time Systems

## **What I'd do differently**

The biggest gap in my testing was timing control. My yield-removal result, only a 1–2 µs difference between the induced-failure run and the normal run, should have been the most dramatic number in the whole table, and instead it was nearly flat. I explained why in my writeup (the test window likely already had a scheduler tick close by), but if I were redoing this, I wouldn't settle for an explanation after the fact. I'd design the induced-failure test to deliberately press the button at a point mid-period on a lower-priority task, so the "wait for the next tick" penalty actually shows up in the data instead of getting hidden by favorable timing.

I'd also stress-test the semaphore path on purpose. My hazard analysis flags that `xSemaphoreGiveFromISR` can silently drop a second press if it arrives before the bottom-half task drains the first — but I never actually tried to trigger that. A tighter double-press, faster than my debounce window, would have either produced a missed count I could point to directly, or shown the mechanism is more forgiving than I assumed. Right now that hazard is reasoned from the code, not from a measurement, and I'd rather have both.

And I'd catch the debounce documentation mismatch earlier. My header comment said 200 µs; the actual `DEBOUNCE_US` value was 100000 \- 100 ms. That's a 500x difference, and it sat unnoticed until I was writing up the hazard analysis. Next time I'd verify every constant against its comment as a first pass, before any latency runs, since a re-press rate claim built on the wrong number would have undermined the whole idle-vs-loaded comparison.

## **What was harder than expected**

Reasoning about the loaded-run numbers took longer than I expected. Seeing the notification path go from 32 µs idle to 17706 µs loaded, a 553x increase, while the semaphore path only degraded 4.69x initially looked backwards to me, since the whole point of the notification path was that it's faster. It took tracing through the priority ladder carefully to see that the *relative* penalty is a function of how small the idle baseline was to begin with, not a sign that notifications are somehow worse under contention. A path that starts at 32 µs and gets hit by the same absolute delay as a path starting at 2194 µs is always going to show a bigger multiplier. That distinction, absolute latency added versus relative multiplier, is easy to state and easy to get backwards under time pressure while writing up results.

Cross-checking my own timestamps against the Wokwi logic analyzer was also more finicky than expected. Getting the analyzer capture and the in-code `esp_timer_get_time()` numbers to agree meant being careful about exactly which edge on GPIO19 corresponds to which line in the ISR, and it was easy to second-guess a "close enough" result versus one that's actually validated.

## **Most valuable thing learned**

The most valuable thing was seeing how much distance there is between "the demo works" and "I have evidence this meets a real-time requirement." Before this project, priority inversion was a concept I could define on an exam. Now it's a specific, named task, Task A, priority 15, 10 ms period, that I can point to as the sole reason the notification path's worst case blew up under load, with a number attached to prove it. That's a different kind of understanding than knowing the definition.

The other piece that stuck with me is the ISO 13850 / IEC 60204-1 framing, that a real industrial E-STOP has to be hardwired and monitored independent of any microcontroller, and that everything I built here, however well-instrumented, is a class exercise and not a compliant safety system. Knowing where the line sits between "software path that performs well in testing" and "system that's actually allowed to be a safety function" feels like exactly the kind of judgment that matters going into hardware and controls-focused roles, and it's not something I would have thought to ask about if the hazard analysis hadn't forced me to look outward from my own test bench.

