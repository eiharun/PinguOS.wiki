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
    - Byte 1: RW
    - Byte 2: DC
    - Byte 3: E
        - Executable
    - Byte 4: S
        - Descriptor type
    - Byte 5-6: DPL
        - Descriptor privilege level
    - Byte 7: P
        - Present bit

### Entry format

| 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 |
| - | - | - | - | - | - | - | - |
| ptr | flag/limit| access | ptr | ptr | ptr | limit | limit | 


## References
- [Reference 1: Global_Descriptor_Table](https://wiki.osdev.org/Global_Descriptor_Table)
- [Reference 2: GTD_Tutorial](https://wiki.osdev.org/GDT_Tutorial)