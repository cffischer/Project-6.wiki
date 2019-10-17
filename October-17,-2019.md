You should be close to finishing the debug code and revising the main program.

In order to understand the algorithms needed for the various "objects" I have found it extremely useful to write small, independent programs with appropriate data structures and modules.  I have been working on orbitals, CSFs, and Blocks for the different J's and Parity's.  I would like you to do the same for Integrals and Matrix elements and suggest you start with Integrals.

There are two types of integrals for in RANGULAR+RMCDHF -- those that arise from calls to ONESCALAR(JA,JB,IA,IB,TSHELL) and those from calls to  RKCO_GG (JA, JB, CORD, 0, 1). So, the basic question is should we plan having an object with a "type" attribute so that the integrals from ONESCALAR are a different type from those of RKCO_gg or should we consider a single list with a scheme for finding the one that is needed.  So Slater type integrals, use "k" as a means of finding where to search.  Note that the scheme for Integrals affects how the Matrix Element module works and late, in RMCDHF, how matrices are generated and how potential and exchange functions are obtained

You already have a program outline for RK, try one for all integrals. Create a Module for the Data structure and a function for allocating memory and for finding integrals in the list, and then a test program to check whether everything is working.  

The next assignment will be to generate a simple module for matrix elements that uses the integral module.  


