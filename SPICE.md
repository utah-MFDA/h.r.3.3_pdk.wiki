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

### Probing and printing HSPICE modules

With Verilog modules the probing and printing I() and V() is different from the regular element implementation. You will need to specify the the module and the internal port with probe and print.

Example Verilog module:
<pre><code>
module va_fnc(plus, minus);
inout plus, minus;
electrical plus, minus;
electrical int1, int2;
branch (int1, int2) br1;
//creates an internal branch br1 between internal
//nodes int1 and int2;
analog begin
</code></pre>

Instantiated in HSPICE in the netlist:

<code>x1 1 2 va_fnc</code>

Examples of probe and print statements of internal nodes:

<code>.print I(x1.plus)</code>

<code>.probe tran I(X1.int1)</code>

<code>int1</code> and <code>plus</code> are internal nodes of va_fnc

from HSPICE User Guide: Simulation and Analysis, B-2008.09, pg 789

## Waveview

This program is useful for displaying results and debugging spice scripts. You can read from .sp, tr#, and sw# for analysis. It is useful to use waveview on .sp scripts to check the circuit/block connections, and variable values.

Using Waveview on .tr# and .sw# scripts to analyze the output signals. Be aware that some changes will not be simulated with .dc (.sw) commands and may require using .tran (.tr) commands instead (active components)


