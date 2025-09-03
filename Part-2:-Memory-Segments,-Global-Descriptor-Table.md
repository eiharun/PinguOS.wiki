TODO

## Global Descriptor Table

* ptr (base) - pointer to the start of the memory segment
* flags:
    - Byte 0: Reserved
    - Byte 1: L:  
        - Long-mode code flag 
        - 64-bit mode, DB must be cleared
    - Byte 2: DB: 
        - Size flag 
        - 0: 16-bit protected mode, 1: 32-bit protected mode segment
    - Byte 3: G: 
        - Granularity flag 
        - The size the limit value is scaled by. 0: 1 byte blocks, 1: 4kb blocks
* limit - Maximum addressable unit (1 byte units, or 4kb pages)
* access:
    - Byte 0: A
        - Accessed
    - Byte 1: RW
        - Read/Write 
        - Code 0: Read, 1: Write
        - Data 0: Write, 1: Read
    - Byte 2: DC
        - Direction
        - Data segment: grows up or down
        - Code Segment: conforming bit...
    - Byte 3: E
        - Executable
        - 0: data, 1: code
    - Byte 4: S
        - Descriptor type
        - 0: system segment, 1: code/data segment
    - Byte 5-6: DPL
        - Descriptor privilege level
        - 0: highest privilege (kernel), 3: lowest privilege (user-space)
    - Byte 7: P
        - Present bit
        - Valid segment

### Entry format

| 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 |
| - | - | - | - | - | - | - | - |
| ptr | flag/limit| access | ptr | ptr | ptr | limit | limit | 


## References
- [Reference 1: Global_Descriptor_Table](https://wiki.osdev.org/Global_Descriptor_Table)
- [Reference 2: GTD_Tutorial](https://wiki.osdev.org/GDT_Tutorial)