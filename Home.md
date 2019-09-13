Welcome to the Controller-for-a-Fax-Based-Printer wiki!

### System I/O diagram: 
The system is connected to a serial fax line (input) and is 
interfaced to motor controls as well as data-in of a printer.  

![System I/O Design](https://github.com/namanag16/Controller-for-a-Fax-Based-Printer/blob/master/system_IO_Design.JPG)

### System Description and Specifications: 
1. Size of the page in the printer is 1024 (rows) x 512 (columns) pixels. Printing 
happens row wise. 
2. Assume only black and white printing, with black and white encoded as ‘1’ 
and ‘0’ respectively. 
3. The data on the fax line is in compressed form. The idea is to compress the 
long chains of same bit and transmit information in terms of variable length 
messages. 
4. Any row can therefore be divided into sections containing long strings of 
either 1’s or 0’s and regions with a random mix of both bits. NC-C—NC-C—
NC-C—and so on. NC = Non-compressible bit-stream, C = Compressible bit-
stream. 


5. The system receives these variable length messages in the form of 
“records”. Each record is comprised of 5 fields- 

 ![Control Record](https://github.com/namanag16/Controller-for-a-Fax-Based-Printer/blob/master/Control_record.JPG)
      
Bits in a record enter the system from here 
6. Control bits encoding- 
a. 00 – Starting or intermediate record of a page 
b. 01 – Ending record of a page 
c. 1x - Ignore 

 

7. Two records may be separated by an arbitrary length of ‘1’ bit stream (idle 
transmission - to be ignored). 
 
![Bit Transmission](https://github.com/namanag16/Controller-for-a-Fax-Based-Printer/blob/master/bit_transmission.JPG)

8. Record encoding can cover bits across two consecutive rows. 
9. Assume initial input to be a long string of logic level ‘1’. 
10. It is guaranteed that at least one of the two fields (NC or C) will have non-
zero length for any word. 
11. The data bits at the fax side come at a rate which is sys_clk / div_factor. 
Here div_factor is a generic parameter to the system and can assume 
values {2, 4, 8}. Therefore the clock to sample fax_line can be derived 
internally from sys_clk. Everything else including the printer interface 
works at sys_clk. 
12. After successfully collecting data for the entire page in uncompressed 
format, the d_ready signal goes high indicating the printer that controller is 
ready with valid data to print, and is held high till all the data corresponding 
to a page is transmitted. 
13. Controller sends data 8 bits/clock on print_data[7:0] port only when 
p_ready signal is also held high along with d_ready. After every row, 
p_ready goes low for few cycles (to be modelled in testbench) and data 
transfer resumes when it is high again. 

![Clock Diagram](https://github.com/namanag16/Controller-for-a-Fax-Based-Printer/blob/master/clock_diagram.JPG)

14. After sending data of one row to the printer, the motor_control line 
asserts a pulse for one clock (while transmitting the last byte of that row) to 
indicate the stepper motor to move one row ahead. 
15. Assume the motor resets itself to initial position automatically after 
completing one entire page (in zero time). 
16. Any further assumption / detail which you feel is relevant for 
implementation is to be documented in the final report. 

Deliverables:  
1. VHDL Entity description of each and every block which will 
be used in your design. It should also contain the micro-architecture 
description in the form of block diagram, clearly showing the 
interconnections between all internal and external ports in the system in a 
pdf. 

2. Code for architecture of all the entities expected. It could 
have functional bugs, but should be cleared of simulation errors. 

3. Report should contain the short documentation of all 
internal blocks, clearly stating any assumption or simplification made. It 
contains description of any test cases developed and good enough testbench. 
