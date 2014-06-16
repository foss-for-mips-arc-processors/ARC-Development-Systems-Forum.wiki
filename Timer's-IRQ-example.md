## Brief
This example demonstrates the Timer's IRQ handling on EMSK board

## Features 
 * Demonstrates minimalistic CRT (C Run-Time) start-up code for EM4/EM6 core
 * Demonstrates how to install handlers dynamically
 * Demonstrates how to work with auxiliary registers in ARC GNU 
 * Demonstrates how to setup timers
 * Demonstrates basic IRQ handling and configuration
 * Demonstrates how to control EMSK LEDs

## Known limitations
 * The example requires ARC 4.8-R4 at least
 * The example works only on EMSK configurations with full register set (reduced register set was not supported by compiler for now)

## Files
 * cachectrl.c -- functions for I/D-cache invalidations
 * cachectrl.h -- support header for cachectrl.c
 * crt0.s -- minimalistic CRT (C Run-Time) start-up code for EM4/EM6 core
 * leds.c -- LEDs initialization and control function
 * leds.h -- support header for leds.c
 * link_arcem4.ln -- linker script for EMSK EM4 configuration 0
 * Makefile -- master makefile
 * Makefile.os_specific -- support makefile with some OS (Windows/Linux) specific stuff
 * setvect.c -- functions to set IRQ/Exceptions dynamically 
 * setvect.h -- support header for setvect.c
 * test.c -- the test application

