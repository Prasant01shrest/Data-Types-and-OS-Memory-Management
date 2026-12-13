# Data Types and OS Memory Management

This repository contains practical laboratory exercises completed as part of the Operating Systems coursework. The exercises use the C programming language and Linux command-line tools to explore operating system concepts, memory management, process address spaces, executable structures, and low-level debugging.

## Repository Structure

```text
.
├── Lab 3/
│   ├── Output/
│   │   ├── Data_Type_Size
│   │   ├── Pointer_Memory_Allocation
│   │   └── Variable_Address
│   ├── Data_Type_Size.c
│   ├── Pointer_Memory_Allocation.c
│   └── Variable_Address.c
│
├── Lab 3.1/
│   ├── Output/
│   │   └── demo2
│   └── demo2.c
│
├── Lab 3.2/
│   ├── Output/
│   │   └── demo
│   └── demo.c
│
└── README.md
```

---

# Lab 3: Data Types and OS Memory Management

### Objective

To understand how C data types relate to memory allocation and how the operating system organizes a process's virtual address space.

### Topics Covered

- Data type sizes across different system architectures.
- Memory allocation and data representation.
- Process memory segments.
- Stack and heap memory management.
- Global and local variable addresses.
- Pointer operations and dynamic memory allocation.
- Virtual memory and process isolation.

### Source Files

| Source File | Description |
|---|---|
| `Data_Type_Size.c` | Uses `sizeof()` to examine the memory sizes of different C data types. |
| `Variable_Address.c` | Demonstrates the memory addresses of global, static, local, and dynamically allocated variables. |
| `Pointer_Memory_Allocation.c` | Demonstrates pointer usage, dynamic memory allocation using `malloc()`, and heap memory access. |

### Compilation and Execution

Navigate to the Lab 3 directory:

```bash
cd "Lab 3"
```

**1. Data Type Size**

```bash
gcc Data_Type_Size.c -o Output/Data_Type_Size
./Output/Data_Type_Size
```

**2. Variable Address**

```bash
gcc Variable_Address.c -o Output/Variable_Address
./Output/Variable_Address
```

**3. Pointer and Memory Allocation**

```bash
gcc Pointer_Memory_Allocation.c -o Output/Pointer_Memory_Allocation
./Output/Pointer_Memory_Allocation
```

### Key Concepts

| Memory Segment | Purpose |
|---|---|
| Text | Stores executable machine instructions. |
| Data | Stores initialized global and static variables. |
| BSS | Stores uninitialized global and static variables. |
| Heap | Stores dynamically allocated memory. |
| Stack | Stores local variables and function execution information. |

---

# Lab 3.1: Auditing of Text and Initialized Data Segments via Hardware Disassembly

### Objective

To investigate the structural composition of the Text (`.text`), Read-Only Data (`.rodata`), and Initialized Data (`.data`) segments using GNU Debugger (GDB) and Linux executable inspection tools.

### Topics Covered

- Text and initialized data segments.
- Read-only data and string literals.
- ELF executable structure.
- GDB debugging and breakpoints.
- Machine instruction disassembly.
- Memory address inspection.
- Hexadecimal memory examination.
- Little-endian and big-endian byte ordering.

### Source File

| File | Description |
|---|---|
| `demo2.c` | Demonstrates initialized global variables, read-only string literals, and executable function addresses. |

### Compilation and Execution

Navigate to the Lab 3.1 directory:

```bash
cd "Lab 3.1"
```

Compile with debugging symbols:

```bash
gcc -g demo2.c -o Output/demo2
```

Run the program:

```bash
./Output/demo2
```

### GDB Debugging

Launch GDB:

```bash
gdb ./Output/demo2
```

Set a breakpoint and execute:

```gdb
break 22
run
```

Inspect executable sections:

```gdb
info files
```

Examine initialized global data:

```gdb
print &data_global_var
x/wx &data_global_var
```

Examine the read-only string:

```gdb
print text_string_literal
x/s text_string_literal
print &text_string_literal
```

Continue execution and exit:

```gdb
continue
quit
```

### Additional Linux Commands

```bash
# Inspect ELF header
readelf -h Output/demo2

# Inspect program headers
readelf -l Output/demo2

# Disassemble executable
objdump -d Output/demo2
```

### Key Concepts

- `.text` contains executable instructions.
- `.rodata` contains read-only constants and string literals.
- `.data` contains initialized global and static variables.
- GDB allows inspection of program execution and memory addresses.
- Memory examination commands allow inspection of raw hexadecimal values.

---

# Lab 3.2: Mapping Process Runtime Topography Using Low-Level Hardware Debugging Infrastructure

### Objective

To investigate the runtime memory layout of a Linux process and understand the boundaries between static memory (`.bss`), dynamically allocated memory (Heap), and local memory (Stack).

### Topics Covered

- Process virtual address spaces.
- BSS memory allocation.
- Heap and stack memory management.
- Runtime memory address mapping.
- GNU Debugger (GDB).
- Breakpoints and runtime inspection.
- CPU stack pointer examination.
- Linux process memory mappings.

### Source File

| File | Description |
|---|---|
| `demo.c` | Demonstrates BSS, stack, and heap memory allocation by printing their runtime addresses. |

### Compilation and Execution

Navigate to the Lab 3.2 directory:

```bash
cd "Lab 3.2"
```

Compile with debugging symbols:

```bash
gcc -g demo.c -o Output/demo
```

Run the executable:

```bash
./Output/demo
```

### GDB Debugging

Launch GDB:

```bash
gdb ./Output/demo
```

Set a breakpoint and start execution:

```gdb
break 23
run
```

Inspect the executable memory sections:

```gdb
info files
```

Inspect the BSS variable:

```gdb
print &bss_global_var
```

Inspect the process memory mappings:

```gdb
info proc mappings
```

Inspect stack variables and memory:

```gdb
print stack_local_var
print &stack_local_var
x/4wx $sp
```

Inspect dynamically allocated heap memory:

```gdb
print heap_ptr
x/1wd heap_ptr
```

Continue execution and exit:

```gdb
continue
quit
```

### Additional Linux Commands

```bash
# Inspect ELF program headers
readelf -l Output/demo
```

### Key Concepts

- `.bss` stores uninitialized global and static variables.
- The Stack stores local variables and function execution data.
- The Heap provides dynamically allocated memory through functions such as `malloc()`.
- GDB allows inspection of runtime addresses and memory contents.
- Linux provides separate virtual address spaces for individual processes.
- Stack and heap memory regions generally grow toward one another on conventional process layouts.

---

## Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| C Programming Language | Implementing laboratory programs. |
| GCC | Compiling C source files. |
| Linux | Operating system environment for practical exercises. |
| GNU Debugger (GDB) | Debugging and inspecting program execution and memory. |
| `readelf` | Examining ELF executable structures and program headers. |
| `objdump` | Disassembling executable machine instructions. |
| Git | Version control. |
| GitHub | Hosting and managing the laboratory repository. |

## Overall Learning Outcomes

These laboratory exercises provide practical experience in:

1. Understanding C data types and their memory requirements.
2. Exploring how operating systems organize virtual process memory.
3. Identifying the differences between Stack, Heap, Data, BSS, and Text segments.
4. Understanding pointers and dynamic memory allocation.
5. Inspecting executable structures using ELF analysis tools.
6. Using GDB to investigate runtime memory addresses and program execution.
7. Understanding how virtual memory provides process isolation.
8. Examining machine-level data representation and byte ordering.

## Author

**Operating Systems – Practical Laboratory Work**

This repository contains the C source code and corresponding compiled executables for the laboratory exercises.
