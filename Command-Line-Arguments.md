Command line arguments are used when we want to avoid test bench recompilation. As the name suggests, we can give values to the program mentioning in the command line. The arguments passed in the command line are accessible in our SV code with the help of system functions called **plusargs**.  

## Plusargs  

### $test$plusargs 

This function is used when there is a need to get some instruction from command line precisely a string to perform the next lines of code. 

> It is to be noted that all characters of the string mentioned in the function should match the plusarg we provide after + in the command line. When the string matches, the function $test$plusargs returns 1 otherwise it returns 0.

**Syntax:**  

`$test$plusargs("string")`   

**Code Snippet 1**

```
module CLI_testargs;
bit x;
initial begin:BEGIN-I
  x=$test$plusargs("START");
  $display("$test$plusargs returns %d",x);
  if(x)
    $display("Start process");
  else
    $display("exit");
end:BEGIN-I
endmodule
```  
-> In the above code snippet, if we give **START** in the CL then we'll get **x=1** and **Start process** is displayed. 

<details><summary>OUTPUT</summary>

<p>

```
$test$plusargs returns 1  
Start process
```

</p>

</details>   

**GitHub code link:** https://github.com/VINUTHNA-SRI/SystemVerilog_Course/blob/b7_Team_BJT/Misc_constructs/Command_Line_Arguments/CLI_testargs.sv  
**GitHub output link:** https://github.com/VINUTHNA-SRI/SystemVerilog_Course/blob/b7_Team_BJT/Misc_constructs/Command_Line_Arguments/CLI_testargs.log


->The below code makes the usage of $test$plusargs in parallel execution of initial blocks.  

**Code Snippet 2**

```
initial begin:BEGIN_I
  x=$test$plusargs("START");
  $display("@%0dns In first begin block",$time);
  $display("@%0dns $test$plusargs returns %d",$time,x);
  if(x)
    $display("@%0dns Start process",$time);
  else
    $display("@%0dns exit",$time);
end:BEGIN_I

initial begin:BEGIN_II
  x=$test$plusargs("START");
  $display("@%0dns In second begin block",$time);
  $display("@%0dns $test$plusargs returns %d",$time,x);
  if(x)
    $display("@%0dns Start process",$time);
  else
    $display("@%0dns exit",$time);
end:BEGIN_II
```

<details><summary>OUTPUT</summary>

<p>

```
@0ns In first begin block
@0ns $test$plusargs returns 1
@0ns Start process
@0ns In second begin block
@0ns $test$plusargs returns 1
@0ns Start process
```

</p>

</details>  

->Since the string **START** is available for both the blocks the functions returns 1 in both at the same timestamp.

**GitHub code link:** https://github.com/VINUTHNA-SRI/SystemVerilog_Course/blob/b7_Team_BJT/Misc_constructs/Command_Line_Arguments/CLI_testargs2.sv  
**GitHub output link:** https://github.com/VINUTHNA-SRI/SystemVerilog_Course/blob/b7_Team_BJT/Misc_constructs/Command_Line_Arguments/CLI_testargs2.log  


### $value$plusarg  

This function is used when we need to take an input value from user through command line which can be further used or modified in the code.  

> In the simulation (in command line) we should explicitly give the value as _string=value_ which follows +.


**Syntax:**  

`$value$plusargs("string=format_specifier",variable_name)`

Here, format_specifier can be %d, %f, %s etc.







> Both the functions $test$plusargs and $value$plusargs are case sensitive.