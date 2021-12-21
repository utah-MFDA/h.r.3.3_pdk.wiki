Each module is verified in verilog with a test bench. The test bench is a verilog module that instantiates the module to test and simulates its behavior to verify the accuracy of the model and code.

# Running a test bench

`iverilog -gverilog-ams -o RectangularChannelTB RectangularChannelTB.va`

the `-gverilog-ams` modifier runs the code in Verilog-AMS.
