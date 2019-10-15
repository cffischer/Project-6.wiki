# Welcome to the Project-6 wiki!

In this project we are writing the Main program for rangular. 

1 IN preparation, we discussed the rang_objects with a test program for possible constructs. 

2. in  /local/cff/share/rangular I had two programs 

    i)  loadorbs that reads the orbital set and defines a data structure.   This is independent of the block

    ii) lodcsfs  sets up the block "object" and then reads the CSFs and loads their quantum numbers.   There is some issue with how thelatest version of GRASP (which may be different from the earlier one) deals with the JCUP array.  Some debug
information is needed.  I have done some myself but want to confirm the result and then continue with the debugging of this work.

3. I set up a tentative procedure for generating lists of integrals for RK.  But rangualar (or rather RMCDHF) also uses T-integrals.  So we need to generalize the process. 

4. When generating the expressions for matrix elements, lists of integrals will be generated for which blocks of data will be stored as a linked list and then written to a file.  Actually, in rangular the data could be written directly to a file but in RMCDHF it could be stored in a linked list.

It will be your task to implement 3. and 4. and define the program. From your tentative main program (which actually does no calculations) I deduce that you have not written large programs. I asked you to review the main program for DBSR_HF to see how such programs are written, but since I am more familar with SPHF ( a non-reltivistic spline Hartree-Fock program) I have uploaded an SPHF repository.  

Please study the main program of SPHF carefully.  Note that a main program should be like a Table-of-contents -- it explains the general approach to a solution without dealing with details.  Here are some questions to try to answer.
     
   i) Why were  hf_inout, hf_param USED ? Were both necessary? What is the scope of the variables in these modules?


   ii)  Variable acc and acc_max did not have their type declared.  Why?   How can you test whether hf_inout and hf_param are needed?
 
Then go back and prepare another "Program rangular". 

Before, defining modules, it is good to write little tests, like my tests for loadorbs and lodcsfs to make sure we understand all the issues regarding our algorithm and declare tentative variables.  Once we understand the algorithms we can define modules that reduce the number of USE statements.  

Remember that in object-oriented programming the data-structures and program manipulating the data should form a module. A module is a way of sharing data between routines so that it is not necessary to issue USE statements. The data in the module is accessible to the internal routine.  
