Sections:
- [Bootloader](#bootloader)
- [Using C++](#using-c++)
- [Printf](#printf)
- [Linking](#linking)

## Bootloader - from power on to kernel execution

Writing a bootloader from scratch would be a BIG task. Instead we can use GRUB with multiboot.

> Multiboot is a standard that allows a bootloader to load different kernels in a consistent way. We can write a magic number `0x1BADB002` into the header of the kernel to allow GRUB to detect the binary as a multiboot compliant kernel and loads it to memory.

Initially the kernel is located on the hard drive. When you start your computer, the BIOS (or UEFI) will be copied into the memory, and the CPU's Instruction Pointer (IP) is set to the start of memory where the UEFI is located. The UEFI looks into the hard drive specifically the Master Boot Record  (MBR) which is in the first sector of your hard drive. This section is then loaded into memory, after the UEFI. This is the bootloader, in our case, GRUB.

GRUB is a bit smarter and will be able to read the second partition and read `/boot/grub/grub.cfg` which contains menu entries about where in the hard drive the operating system kernels exist. It switches the CPU into **protected mode (32 bit)** from **real mode (16 bit)** Then it loads the kernel from there, into memory. And the kernel starts executing...

> TODO: Add graphics


## Using C++

## Printf

VGA Buffer address: `0xB8000`

## Linking

