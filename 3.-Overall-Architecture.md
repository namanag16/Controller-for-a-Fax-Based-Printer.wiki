![Micro Architecture ](https://github.com/namanag16/Controller-for-a-Fax-Based-Printer/blob/master/Images/Micro%20Architecture%20of%20System%20Design.JPG)
The design system is divided into four blocks:

1. Fax Machine (fax outline)

2. Telephone (telephone)

3. System Clock (sys clock)

4. Printer (printer)

In addition to this, as the fax works at a clock frequency sys clk/div factor,
we have also declared a clock divider as an entity. This clock divider is for the clock signal of the fax machine and thus is shown inside the fax outline
block. Inside the fax machine, we have three more sub
blocks or modules for performing operations on data and to handle the control signals sent by the fax machine to the printer. The modules/blocks of
fax machine are:

• data store: To store the data coming from the telephone line.

• decoded data: To store the decoded data or the uncompressed form of
the data obtained from the telephone line.

• controller: To handle various control signals sent or received from the
printer for proper printing of page.

Entity for each block is deﬁned according to the block diagram (micro-
architecture.
The entity description is as follows:
```vhdl
library ieee;
use ieee.std logic 1164.all;

ENTITY fax outline IS
PORT(fax line,sys clk fax: IN bit;
p ready: IN bit;
d ready,motor control: OUT bit;
print data: OUT bit vector(7DOWNTO0);
);
END fax outline;

ENTITY fax div clk IS
PORT(sys clk: IN bit;
sys rst: IN bit;
sys clk fax: OUT bit;
);
END fax div clk;

ENTITY telephone IS
PORT(fax line: OUT bit;
);
END telephone;

ENTITY system clock IS
PORT(sys clk: OUT bit;
);
END sys clock;

ENTITY printer IS
PORT(sys clk: IN bit;
d ready,motor control: IN bit;
p ready: OUT bit;
print data: IN bit vector(7DOWNTO0);
data en: IN bit;
);
END printer;

ENTITY data store IS
PORT(fax line: IN bit;
sys clk fax: IN bit;
p ready: OUT bit;
deciph data:OUT bit;
sys rst: IN bit;
);
END data store;

ENTITY decoded data IS
PORT(deciph data: IN bit;
count: OUT bit;
print data: OUT bit vector(7DOWNTO0);
sys rst: IN bit;
row count: OUT bit;
);
END decoded data;

ENTITY controller IS
PORT(motor control: OUT bit;
d ready: OUT bit;
p ready: IN bit;
count: IN bit;
data en: OUT bit;
row count: IN bit;
);
END controller;```