# Tools and IDE Setup
This document covers the various tools and IDE configurations for working on the Kirby 64 ROM;
this not only includes your development environment, but also emulator setup, level converter,
model viewer/editor, sound tools, and more.

## Development Process and IDE Overview
Hacking on Kirby 64 is generally done either on Linux or WSL; set that up first and create a user account.

1. Get Linux or configure WSL (if using Windows)
2. Run `sudo apt update && sudo apt install python3 git gcc-mips-linux-gnu` to install build tools.
3. 



## VS Code Setup

## Emulator Setup

## Level Converter Setup

## Model Viewer Setup

## Sound Tools Setup

## Decomp.me

For decompilation, we use a website called http://decomp.me to do collaborative decompilation of individual functions. This allows the progress of each function to be tracked, collaborated upon, and merged in when completely decompiled.

We have tools for generating the context file used by decomp.me; running the following commands should allow you to set up a decomp.me project for any of the source assembly files in our project.

- Navigate to https://decomp.me
- Create a new Scratch
- Set compiler to "ido 7.1" in the scratch options
- In your project folder, run `make print-CFLAGS` to get the compiler flags that you'll need for the Compiler Flags box
- Select the .s assembly file for the function you're decompiling.
- You can generate a context file (ctx.c) for use in defining all of the static variables and functions used in your application:
- In your project folder, identify the C file which contains the link to the ASM file for the given function.
- Generally, you see something like this:

```c
#ifdef NON_MATCHING
void func_8021E4B0_ovl19() {
    // C implementation
}
#else
#pragma GLOBAL_ASM("asm/nonmatchings/ovl19/helplib/func_8021E4B0_ovl19.s")
#endif
```

- Run `python tools/m2ctx.py path/to/c/file.c` which creates a ctx.c file in the repo with all the relevant context (actually more than what's needed, I generally have to trim out some functions and stuff)
- After the scratch is created, fix all compile errors (but not warnings) and ensure the compiled assembly matches the input file.
- From then on, rename variables as needed to establish context; the goal is to identify argument names, parameter names, and local variable names which accurately describe what is being done.
- Once the function is readable and matches the compiled output, you can place the decompiled code into the NON_MATCHING block in the original C file and replace the #ifdef NON_MATCHING and #pragma GLOBAL_ASM() segment to replace the original assembly.
- Afterwards, ensure that the ROM compiles with `make`, and create a PR with the new code.
