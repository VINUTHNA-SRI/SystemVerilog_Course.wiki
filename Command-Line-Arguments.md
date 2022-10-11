Command line arguments are used when we want to avoid test bench recompilation. As the name suggests, we can give values to the program mentioning in the command line. The arguments passed in the command line are accessible in our SV code with the help of system functions called **plusargs**.  

## Plusargs  

### $test$plusarg 

**Syntax:**  
`$test$plusargs("string")` 

```
module CLI_testargs;
bit x;
initial begin
  x=$test$plusargs("START");
  $display("$test$plusargs returns %d",x);
  if(x)
    $display("Start process");
  else
    $display("exit");
end
endmodule
``` 
 


### $value$plusarg  


**Syntax:**  
`$value$plusargs("string=format_specifier",variable_name)`

Here, format_specifier can be %d, %f, %s etc.