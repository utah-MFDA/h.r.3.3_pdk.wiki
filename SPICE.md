This page will describe how to compile SPICE scripts and validate with Custom Waveview

Download the appropriate set-up scripts and make sure tcsh sources them. What this does is link the terminal command to the tool locations. This is critical to run HSPICE and Custom Waveview.

# Commands and running code

To compile code with HSPICE analyze the results with Custom Waveview simply run:

#### HSPICE:

<code>hspice srcipt.sp</code>

#### Custom Waveview:

<code>wv result.sw#(or .tr#, .sp)</code>

## SPICE

All spice code will be developed in .sp files that output a variety of files, the important ones are .sw# (.dc block), .tr# (.tran block), and .valog.

You can compile a spice script simply with:

<code>hspice code.sp</code>

and output a couple files:

.valog file will contain any error codes and variables printed with commands such as #display

.sw# a steady state code that runs from a .dc block in the script

.tr# a transient command that runs from a .tran block that requires more setup with the potential/flow sources
    (more later start with PWL command)

## Waveview

This program is useful for displaying results and debugging spice scripts. You can read from .sp, tr#, and sw# for analysis. It is useful to use waveview on .sp scripts to check the circuit/block connections, and variable values.

Using Waveview on .tr# and .sw# scripts to analyze the output signals. Be aware that some changes will not be simulated with .dc (.sw) commands and may require using .tran (.tr) commands instead (active components)

