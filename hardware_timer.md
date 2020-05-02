A high-frequency hardware timer exists in the Virtual Boy that can be used by programs to perform accurate timing of activities. The timer is a 16-bit value that counts down by 1 each tick, and reloads a preset value once it reaches 0.

### 0x02000020 - Timer Control Register (R/W, with exceptions)
```
Bits 7-5   ---   Not used
Bit  4     R/W   Tick Interval
Bit  3     R/W   Enable Timer Zero Interrupt
Bit  2      W    Clear Timer Zero Status
Bit  1      R    Timer Zero Status
Bit  0     R/W   Enable Timer
```
Tick Interval configures the amount of time between timer ticks:

```
• 0 - 100 microseconds per tick
• 1 - 20 microseconds per tick
```

A microsecond is one millionth of a second. This bit can be updated while Enable Timer is set. Editor's Note: One source discourages changing the tick interval while the timer is enabled, but testing has shown that it works.

Setting Enable Timer Zero Interrupt to 1 will allow Timer Zero interrupt to be raised when Timer Zero Status becomes set. Timer Zero interrupts have an exception code of `0xFE10` and branch CPU execution to `0xFFFFFE10`. _Editor's Note: Will the interrupt be raised only when the timer counts down from 1, or whenever the timer is zero?_

Setting Clear Timer Zero Status to 1 resets the Timer Zero Status bit and acknowledges Timer Zero interrupts. The Timer Zero interrupt handler must first set Enable Timer Zero Interrupt to 0, then set Clear Timer Zero to 1 in order to acknowledge the interrupt. Due to this, the Timer Zero interrupt handler must re-enable the timer in order for future interrupts to be raised. Setting this bit to 0 will have no effect; its only purpose is to clear the Timer Zero Status bit.

Timer Zero Status will be set to 1 when the timer reaches 0. This must be cleared by setting Clear Timer Zero Status to 1 while the timer is disabled. Editor's Note: If this flag is not cleared, will the timer remain at 0?

Setting Enable Timer to 1 will activate the timer and it will begin to count down from its most recent count value. Setting this bit to 0 will stop the timer.

### 0x02000018 - Timer Counter/Reload Low (R/W)
### 0x0200001C - Timer Counter/Reload High (R/W)
```
Bits 7-0   Timer Counter (R)/Timer Reload Value (W)
```
Reading from these registers will return the current counter value. Take care when reading these registers while the timer is active, as it's possible to construct an improper result due to timer operations between reads.

Writing to these registers will specify a new value for the timer to reload after it reaches 0. Writing to either of these registers will load all 16 bits of the timer's reload value to the timer's current count.