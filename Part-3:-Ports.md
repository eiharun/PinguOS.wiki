# How to communicate with the hardware?

First we need to have an interface to communicate through: [port.h](https://github.com/eiharun/PinguOS/blob/056bf4fc5a26d5dbebb7a204be40139c1c2cc732/port.h)

## out(b/w/l) & in(b/w/l) x86 instructions

- (out/in)b: 8 bit
- (out/in)w: 16 bit
- (out/in)l: 32 bit

These instructions mean output to port and input to port.

### Example

#### OUT
```asm
OUT DX, AL  ; Write byte from AL to port specified in DX
OUT DX, AX  ; Write word from AX to port specified in DX
OUT DX, EAX ; Write doubleword from EAX to port specified in DX
```

#### IN
```asm
IN AL, DX  ; Read byte from port specified in DX into AL
IN AX, DX  ; Read word from port specified in DX into AX
IN EAX, DX ; Read doubleword from port specified in DX into EAX
```

These can be written in C using inline assembly

## Programmable Interrupt Controller (PIC)

The PIC is an IC that help the CPU out with interrupt requests. For example the keyboard is connected to IRQ01 of the PIC, which we can communicate with through OUT/IN and out Ports class in ports.h

TODO

## References

- [PIC](https://en.wikipedia.org/wiki/Programmable_interrupt_controller)
