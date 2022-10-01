# Coverage  

Coverage is a generic term for measuring progress to complete design verification. Coverage report are read in percentage.

**Need for coverage**  
To help us to understand whether all features of design is measured and to know whether every line in the code is executed or not.

**Types of coverage**
1)  Code Coverage  
2)  Functional Coverage

### Code Coverage
Code coverage deals with the implementation part that is, it checks whether your tests exercised the “implementation” of the design specification, but it won’t check the verification plan. 
It will measures the quality of testcase
1.	Line Coverage: Checks how many lines have been executed.
2.	Path Coverage: Checks in which path the code have been executed.
3.	Toggle Coverage: Checks which single bit variable have/had the values 0 or 1.
4.	FSM Coverage: Checks which state and transitions in a state machine have been visited.

### Functional Coverage
Functional coverage defines how much of the design specification has been exercised in verification or Functional coverage measures the progress of all tests in fulfilling the verification plan requirements. It measures the quality of DV.  

Difference between Functional Coverage and Code Coverage    

|S.No.| Functional Coverage |Code Coverage|
|:---------|:-------------------|:---------|
|1.|Checks how well the stimulus is covering various functionality |Checks how well code is tested by stimulus |
|2.|If any block of code is missing in the design, functional coverage can identify that mistake |If any block of code is missing in the design, code coverage cannot identify that mistake |  
|3.|Depends on design specification |Depends on design code|

**Limitations**  
If there are 15 features in the design and if we mentioned only 10 features of them, it will conclude that all the featured are covered. So make sure to include all design features is included in functional coverage block.  

**Need**  
Functional coverage is needed to track whether all the DUT features have been verified and measures the quality of verification. Functional coverage help us to target the DUT features that are unverified.  


