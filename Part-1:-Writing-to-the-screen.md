Sections:
- [Bootloader](#bootloader)
- [Using C++](#using-c++)
- [Printf](#printf)
- [Linking](#linking)

## Bootloader - from power on to kernel execution

Writing a bootloader from scratch would be a BIG task. Instead we can use GRUB with multiboot.

> Multiboot is a standard that allows a bootloader to load different kernels in a consistent way. We can write a magic number `0x1BADB002` into the header of the kernel to allow GRUB to detect the binary as a multiboot compliant kernel and loads it to memory.

Initially the kernel is located on the hard drive. When you start your computer it starts executing the BIOS (or UEFI) from the motherboard's ROM. The UEFI looks into the hard drive specifically the Master Boot Record  (MBR) which is in the first sector of your hard drive. This section is then loaded into memory, after the UEFI. This is the bootloader, in our case, GRUB.

GRUB is a bit smarter and will be able to read the second partition and read `/boot/grub/grub.cfg` which contains menu entries about where in the hard drive the operating system kernels exist. It switches the CPU into **protected mode (32 bit)** from **real mode (16 bit)** Then it loads the kernel from there, into memory. And the kernel starts executing...

<img width="1024" height="1536" alt="image" src="https://github.com/user-attachments/assets/83ae792b-e544-41e1-bb51-f3843b572723" />

## Using C++

One advantage of using C++ over C is that it allows us to use object oriented behaviors. However there are a few things that need to be done to enable this.

1. Setting the stack pointer
    - This is done in [loader.S](https://github.com/eiharun/PinguOS/blob/137c85572eeb2b80078bf42ac637978168f9ce83/loader.S#L16C14-L16C17). A stack size of 2MB is determined and reserved in the .bss section
2. Calling constructors for any/all static or global objects
    - Normally in Linux or any other operating system, this is already automatically done for you. But since we're writing our own kernel, we need to do it manually.
    - This is done in [kernel.cpp](https://github.com/eiharun/PinguOS/blob/137c85572eeb2b80078bf42ac637978168f9ce83/kernel.cpp#L13), we get the start and end addresses of the section containing the pointers to the static/global object constructors. These are run before the main program. We can simply iterate through the addresses and call the constructor function.

## Printf

Now we can print something on a VGA display. In [kernel.cpp](https://github.com/eiharun/PinguOS/blob/137c85572eeb2b80078bf42ac637978168f9ce83/kernel.cpp), there is a main function, which is the entry point of the kernel. Within this, `printf` is called. But since we're writing a kernel, we can't rely on dynamically linked libraries (where printf is defined). Instead we must implement our own function.

In order to write to the screen, we can use a memory mapped i/o (MMIO) device like VGA.

VGA text mode buffer address: `0xB8000`

Starting at this address, we can write our characters to the low-byte in memory (high-byte is for colors), incrementing the pointer to it to write more characters.

A basic implementation looks like this:
```c++
void printf(int8_t* string){
    uint16_t* vga_buffer = (uint16_t*) 0xb8000;
    for(int i=0; string[i] != '\0'; ++i){
        vga_buffer[i] = (vga_buffer[i] & 0xFF00) | string[i];
    }
}
```


## Linking

I'm not at all experienced with linkers, but ... TODO

>Define memory layout.
Place sections like .text, .data, .bss.
Export symbols (start_ctors, etc.).
