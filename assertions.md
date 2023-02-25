# What is difference between |-> and ##0 ?

a -> b means "if a is true then b should be true" (useful).

This does not and is usually not very useful:

a ##0 b means "a and b should be both true at all times" (not very useful).


a ##0 b: In this expression if a is not asserted then it shows failure.
When a is asserted(1) and on same time stamp b is not asserted then also shows failure.

a |-> b: In this expression if a is asserted and b is not asserted then it will show a failure.
If a is not asserted then it is not going to check whether b is asserted or not. This behavior is different than a ##0 b.

If you apply different inputs data then you can see that expression a ##0 b will give you more failure than a |-> b. Reason for same is already explained above.

One more thing to note down is "The implication construct can be used only with property definitions. It cannot be used in sequences."






Implication operator (|->) is similar to if condition. The LHS of implication is antecedent and RHS is consequence.

Implication operator evaluates consequence only when antecedent is true. If no antecedent is found the implication returns vacuous (notional) pass.

##0 checks if an expression is occurred in same clock cycle or not..

Eg:- In a##0b, error condition is when:

If a is true and b doesn't occur at same posedge
After start of assertion, whenever a is not true, it will throw an error
In a|->b , error condition is when:

Only if a is true and b doesn't occur at same posedge






When dealing with SystemVerilog Assertions, always think in terms of sequences (if you have done VMM/UVM based simulation, it will be even more easier to connect).

If a and b are two sequence of event, then

a |-> b means sequence b should be triggered when sequence a
a ##0 b means that sequence a and b should happen simultaneously




The bigest difference between these two constructs is that |-> is an overlapping implication property operator, and ##0 is an overlapping sequence operator. That has ramifications on where you can use these operators, and what can appear on the LHS and RHS of these operators.











# Repetition Operators:

![repetition](https://user-images.githubusercontent.com/110448382/194774531-c8270872-9bd5-4a44-9904-a4a8dbdf1508.png)

                                   Figure.. Types of repetition operator


### Consecutive repetition


`property p;  `  
`@(posedge clk) a |-> ##1 b ##1 b ##1 b;  `  
`endproperty   `  
`a: assert property(p);` 

The above property checks that, if the signal “a” is high on given posedge of the clock, the signal “b” should be high for 3 consecutive clock cycles.

The Consecutive repetition operator is used to specify that a signal or a sequence will match continuously for the number of clocks specified.  

**Syntax:** 

`signal [*n] or sequence [*n]`
 
"n" is the number of repetitions.

with repetition operator above sequence can be re-written as,   
  
 ` property p;`  
  `@(posedge clk) a |-> ##1 b[->3] ##1 c;`  
  `endproperty`  

  `a: assert property(p);`


**Example:** 

    module consecutive_repetition;     
      bit clk,a,b;   
 
     always #5 clk = ~clk; //clock generation  
 
     initial begin  
       a=0; b=0;  
       #15 a=1; b=0;  //15  
       #10 a=0; b=1;  //25  
       #10 a=0; b=1;  //35  
       #10 a=0; b=1;  //45  
       #10 a=1; b=1;  //55  
       #10 a=0; b=1;  //65  
       #10 a=0; b=1;  //75  
       #10 a=0; b=0;  //85  
       #10 a=1; b=0;  //95  
       #10 a=0; b=0;  //105  
       #10 a=1; b=1;  //115  
       #10 a=0; b=1;  //125  
       #10 a=0; b=1;  //135  
       #10 a=0; b=0;  //145  
       #10 a=0; b=0;  //155  
       #10;  
       $finish;  
     end  
   
     //property definition  
     property p;  
       @(posedge clk) a |-> ##1 b[*3];  
     endproperty  

     //calling assert property  
     a_1: assert property(p)  
           $info("Pass");  
         else  
           $info("Fail");  
   
    endmodule   

**Output:** 

In below figure,At 15ns a=1, and after 1 clock-cycle(##1) b =1 for 3 consecutive clock cycle.Hence , $info displayed as pass at 55ns.
At 55ns a=1, but after 1 clock-cycle b=1 for only 2 cosecutive times. Hence $info displayed fail at 95ns.
At 95ns a=1, but b=0 after 1 clock-cycle.Hence $info displayed fail at 105ns.



![con](https://user-images.githubusercontent.com/110448382/194801481-78f094a4-6216-4874-bb41-8034255880be.png)

                                   Figure.. Consecutive repetition operator output

**Waveform Output:**


![con](https://user-images.githubusercontent.com/110448382/194813947-7ec5f1f9-ffb6-4c80-b9ce-0ed03244b90e.png)

                                   Figure.. Consecutive repetition waveform output



### go to repetition  

The go-to repetition operator is used to specify that a signal will match the number of times specified not necessarily on continuous clock cycles.   
  
 **Syntax:** 

`signal [->n]`    
  
`property p;`  
  `@(posedge clk) a |-> ##1 b[->3] ##1 c;`  
`endproperty`    

`a: assert property(p);`  
  
  
The above property checks that, if the signal “a” is high on given posedge of the clock, the signal “b” should be high for 3 clock cycles followed by “c” should be high after ”b” is high for the third time.  

**Example:**

    module goto_repetition;  
     bit clk,a,b,c;   
 
     always #5 clk = ~clk; //clock generation  
   
     initial begin  
       a=0; b=0;  
       #15 a=1; b=0; c=0; //15  
       #10 a=0; b=1; c=0; //25  
       #10 a=0; b=1; c=0; //35  
       #10 a=0; b=0; c=0; //45  
       #10 a=0; b=1; c=0; //55  
       #10 a=0; b=0; c=0; //65  
       #10 a=0; b=0; c=0; //75  
       #10 a=1; b=0; c=0; //85  
       #10 a=0; b=1; c=0; //95  
       #10 a=0; b=0; c=0; //105  
       #10 a=0; b=1; c=0; //115  
       #10 a=0; b=0; c=0; //125  
       #10 a=0; b=1; c=0; //135  
       #10 a=0; b=0; c=1; //145  
       #10 a=0; b=0; c=0; //155  
       #10;  
       $finish;  
     end  
 
     //property definition  
     property p;  
       @(posedge clk) a |-> b[->3] ##1 c;  
     endproperty  
     //calling assert property  
       a_1: assert property(p)  
           $info("Pass");  
         else  
           $info("Fail");  

     endmodule  


**Output:**

In below figure, at 15ns a=1, b can be 1 on any clock-cycle for 3 times, not necesserily on consecutive clock-cycle and c=1 after 1 clock-cycle follwed by b, but c=0 at 65ns. Hence, $info displayed fail at 75ns.
At 85ns a=1, and b=1 for 3 times then c=1 after 1 clock-cycle(##1) i.e at 145ns. Hence, $info displayed pass at 155ns.


![goto](https://user-images.githubusercontent.com/110448382/194801502-de8443b9-1204-4bb9-9ba6-42cf56e3483c.png)

                                   Figure.. go to repetition operator output

**Waveform Output:**


![goto](https://user-images.githubusercontent.com/110448382/194814003-9e12ddb2-139e-46df-9cef-b6551e70e27d.png)

                                   Figure.. go to repetition waveform output


### Nonconsecutive repetition  

This is very similar to “go to” repetition except that it does not require that the last match on the signal repetition happens in the clock cycle before the end of the entire sequence matching.   
  
**Syntax:** 

`signal [=n]`  

Only expressions are allowed to repeat in “go to” and “nonconsecutive” repetitions. Sequences are not allowed.

**Example:**

    module nonconsecutive_repetition;  
     bit clk,a,b,c;   
 
     always #5 clk = ~clk; //clock generation  
   
     initial begin  
       a=0; b=0;  
       #15 a=1; b=0; c=0; //15  
       #10 a=0; b=1; c=0; //25  
       #10 a=0; b=1; c=0; //35  
       #10 a=0; b=0; c=0; //45  
       #10 a=0; b=1; c=0; //55  
       #10 a=0; b=0; c=0; //65  
       #10 a=0; b=0; c=1; //75  
       #10 a=0; b=0; c=0; //85  
       #10 a=1; b=1; c=0; //95  
       #10 a=0; b=0; c=0; //105  
       #10 a=0; b=1; c=0; //115  
       #10 a=0; b=0; c=0; //125  
       #10 a=0; b=1; c=0; //135  
       #10 a=0; b=0; c=1; //145  
       #10 a=0; b=0; c=0; //155  
       #10;  
       $finish;  
     end  
 
     //property definition  
     property p;  
       @(posedge clk) a |-> b[=3] ##1 c;  
     endproperty  
     //calling assert property  
       a_1: assert property(p)  
           $info("Pass");  
         else  
           $info("Fail");  

     endmodule  


**Output:**

In below figure, at 15ns a=1, b=1 for 3rd time at 55ns(not necessarily on consecutive clock-cycle) and c can be 1 at any clock-cycle after 1 clock-cycle(##1) delay.Hence, $info displayed Pass at 85ns.
At 95ns a=1 and b=1 for 3rd time at 135ns and c=1 at 145ns.Hence $info displayed Pass at 155ns.


![noncon](https://user-images.githubusercontent.com/110448382/194801519-008f6fea-e659-451f-b08f-f6d002797ac8.png)

                                   Figure.. nonconsecutive repetition operator output

**Waveform Output:**


![noncon](https://user-images.githubusercontent.com/110448382/194814037-0a364f41-f5d2-430c-b03d-f083d6929248.png)

                                   Figure.. nonconsecutive repetition waveform output

---


# SVA Methods  

![sva_method](https://user-images.githubusercontent.com/110448382/194774563-d15bc288-6fae-460f-b8bf-f6826411ef7f.png)

                                   Figure.. Types of SVA Methods

  
### $rose  

**Syntax:** 

`$rose(boolean expression or signal name)`  

returns true if the least significant bit of the expression changed to 1. Otherwise, it returns false.  


`sequence seq_rose;  `    
`@(posedge clk) $rose(a)`    
`endsequence`    

Sequence seq_rose checks that the signal “a” transitions to a value of 1 on every positive edge of the clock. If the transition does not occur, the assertion will fail.  

**Example:**

    module rose;  
     bit clk,a,b;    
 
     always #5 clk = ~clk; //clock generation  
 
     initial begin  
       a=0; b=0;  
       #15 a=1; b=0;  //15  
       #10 a=0; b=0;  //25  
       #10 a=1; b=1;  //35  
       #10 a=0; b=0;  //45  
       #10 a=1; b=1;  //55  
       #10 a=0; b=0;  //65  
       #10 a=1; b=1;  //75  
       #10 a=1; b=1;  //85  
       #10 a=1; b=0;  //95  
       #10 a=0; b=0;  //105  
       #10 a=1; b=0;  //115  
       #10 a=0; b=0;  //125  
       #10 a=1; b=0;  //135  
       #10 a=1; b=0;  //145  
       #10;  
       $finish;  
     end  
 
     //property definition  
     property p;  
       @(posedge clk) a |-> $rose(b);  
     endproperty  
     
     //calling assert property  
       a_1: assert property(p)  
           $info("Pass");  
         else  
           $info("Fail");  
 
     endmodule  

 
**Output:**

In below figure, a=1 at 15ns but b=0 as it was before.Hence, $info displayed Fail at 25ns.
At 55ns a=1 and b transitioned to 1 (prviously b=0 at 45ns). Hence, $info displayed Pass at 65ns




![rose](https://user-images.githubusercontent.com/110448382/194801539-8b896ded-6853-4d69-b6f1-ab61f222fa4c.png)

                                   Figure.. $rose method output

**Waveform Output:**


![rose](https://user-images.githubusercontent.com/110448382/194814139-a8addf37-8d1a-4ab5-8d0f-4286af346844.png)

                                   Figure.. $rose waveform output
 
  
### $fell 

**Syntax:** 

`$fell(boolean expression or signal name)`  
  
returns true if the least significant bit of the expression changed to 0. Otherwise, it returns false.  
  
`sequence seq_fell;`  
  `@(posedge clk) $fell(a);`  
`endsequence`    
  
Sequence seq_fell checks that the signal “a” transitions to a value of 0 on every positive edge of the clock. If the transition does not occur, the assertion will fail.

**Example:**

    module fell;  
     bit clk,a,b;   
 
     always #5 clk = ~clk; //clock generation  
 
     initial begin
           a=0; b=0;
       #15 a=1; b=0;  //15
       #10 a=0; b=1;  //25
       #10 a=1; b=0;  //35
       #10 a=0; b=0;  //45
       #10 a=1; b=1;  //55
       #10 a=0; b=0;  //65
       #10 a=1; b=1;  //75
       #10 a=1; b=0;  //85
       #10 a=1; b=0;  //95
       #10 a=0; b=0;  //105
       #10 a=1; b=0;  //115
       #10 a=0; b=0;  //125
       #10 a=1; b=0;  //135
       #10 a=1; b=0;  //145
       #10;
       $finish;
     end
 
     //property definition  
     property p;  
       @(posedge clk) a |-> $fell(b);  
     endproperty  
     
     //calling assert property  
       a_1: assert property(p)  
           $info("Pass");  
         else  
           $info("Fail");  
 
     endmodule  

**Output:**

In below figure, a=1 at 15ns but b=0 as it was.Hence $info displayed as Fail at 25ns.
At 35ns a=1 and b transitioned from 1 to 0 (previosly b=1 at 25ns).Hence, $info displayed as Pass at 45ns.


![fell](https://user-images.githubusercontent.com/110448382/194803984-3f0a1ca5-ae11-4df4-8199-f948f97adead.png)

                                   Figure.. $fell method output

**Waveform Output:**


![fell](https://user-images.githubusercontent.com/110448382/194814198-c225b734-0697-487a-9e71-5d3edc84ecc1.png)

                                   Figure.. $fell waveform output


### $stable
  
**Syntax:** 

`$stable(boolean expression or signal name)`  
    
returns true if the value of the expression did not change. Otherwise, it returns false.  
  
`sequence seq_stable;`    
  `@(posedge clk) $stable(a);`    
`endsequence`      
  
Sequence seq_stable checks that the signal “a” is stable on every positive edge of the clock. If there is any transition occurs, the assertion will fail  
  

**Example:**

    module stable;  
     bit clk,a,b;    
 
     always #5 clk = ~clk; //clock generation  
 
     initial begin
           a=0; b=0;
       #15 a=1; b=0;  //15
       #10 a=0; b=0;  //25
       #10 a=1; b=1;  //35
       #10 a=0; b=0;  //45
       #10 a=1; b=1;  //55
       #10 a=0; b=0;  //65
       #10 a=1; b=1;  //75
       #10 a=1; b=1;  //85
       #10 a=1; b=0;  //95
       #10 a=0; b=0;  //105
       #10 a=1; b=0;  //115
       #10 a=0; b=1;  //125
       #10 a=1; b=0;  //135
       #10 a=1; b=0;  //145
       #10;
       $finish;
     end
 
     //property definition  
     property p;  
       @(posedge clk) a |-> $stable(b);  
     endproperty  
     
     //calling assert property  
       a_1: assert property(p)  
           $info("Pass");  
         else  
           $info("Fail");  
 
     endmodule  


**Output:**

In below figure, a=1 at 15ns and b=0 as it was in previous cycle.Hence, $info displayed Pass at 25ns.
At 35ns a=1 but b transitioned from 0 to 1.Hence, $info displayed as Fail at 45ns.


![stable](https://user-images.githubusercontent.com/110448382/194804045-6724feef-d759-4502-a3b1-24b0b6e59002.png)

                                   Figure.. $stable method output

**Waveform Output:**


![stable](https://user-images.githubusercontent.com/110448382/194814344-792d6ce6-337c-4adf-9b68-d7c52774b58c.png)

                                   Figure.. $stable waveform output


### $past    
  

**Syntax:** 

`$past(signal_name, number of clock cycles)`
  
provides the value of the signal from the previous clock cycle.

Below Property checks that, in the given positive clock edge, if the “b” is high, then 2 cycles before that, a was high.  
  
`property p;`    
  `@(posedge clk) b |-> ($past(a,2) == 1);`    
`endproperty`  
`a: assert property(p);`     
  

**Example:**

    module past;  
     bit clk,a,b;  
 
     always #5 clk = ~clk; //clock generation  
 
     initial begin
           a=0; b=0;
       #15 a=1; b=1;  //15
       #10 a=0; b=0;  //25
       #10 a=1; b=1;  //35
       #10 a=0; b=0;  //45
       #10 a=1; b=1;  //55
       #10 a=0; b=0;  //65
       #10 a=1; b=1;  //75
       #10 a=1; b=1;  //85
       #10 a=1; b=0;  //95
       #10 a=0; b=0;  //105
       #10 a=1; b=0;  //115
       #10 a=0; b=0;  //125
       #10 a=1; b=0;  //135
       #10 a=1; b=0;  //145
       #10;
       $finish;
     end
 
     //property definition  
     property p;  
       @(posedge clk) a |-> ($past(b,2) == 1);  
     endproperty  
     
     //calling assert property  
       a_1: assert property(p)  
           $info("Pass");  
         else  
           $info("Fail");  
 
     endmodule  

  
**Output:**

In below figure, a=1 at 15ns,but b was not 1 in 2 clock-cycles before that. Hence, $info displayed as Fail at 25ns.
At 35ns a=1 and 2 clock-cycles before that b =1 i.e at 15ns. Hence, $info displayed Pass at 45.


![past](https://user-images.githubusercontent.com/110448382/194804066-b2be8466-c55d-4ef7-9494-74199e9ad333.png)

                                   Figure.. $past method output

**Waveform Output:**


![past](https://user-images.githubusercontent.com/110448382/194814394-f7408f18-ba3c-47d9-acf6-3d872fb8d9c9.png)

                                   Figure.. $past waveform output


  
### $past construct with clock gating  
  
The $past construct can be used with a gating signal. on a given clock edge, the gating signal has to be true even before checking for the consequent condition.  
  

**Syntax:** 

`$past (signal_name, number of clock cycles, gating signal)`  
  
Below Property checks that, in the given positive clock edge, if the “b” is high, then 2 cycles before that, a was high only if the gating signal “c’ is valid on any given positive edge of the clock.  
  
`Property p;`    
  `@(posedge clk) b |-> ($past(a,2,c) == 1);`    
`endproperty`    
`a: assert property(p);`    
  
    

**Example:**
  
 
### Built-in system functions  
  
### $onehot(expression)  
* checks that only one bit of the expression can be high on any given clock edge.

**Syntax:**

`a_1: assert property( @(posedge clk) $onehot(state) ); ` 

Assert statement a_1 checks that the bit vector “state” is one-hot.

**Example:**

    module onehot;  
     bit clk,a;  
     logic [4:0] b;  
 
     always #5 clk = ~clk; //clock generation  
 
     initial begin
           a=0; b=5'b00000;
       #15 a=1; b=5'b00100;  //15
       #10 a=0; b=5'b01000;  //25
       #10 a=1; b=5'b01000;  //35
       #10 a=0; b=5'b01000;  //45
       #10 a=1; b=5'b10000;  //55
       #10 a=0; b=5'b10000;  //65
       #10 a=1; b=5'b11000;  //75
       #10 a=0; b=5'b01100;  //85
       #10 a=1; b=5'b01100;  //95
       #10 a=0; b=5'b01000;  //105
       #10 a=1; b=5'b11100;  //115
       #10 a=0; b=5'b01000;  //125
       #10 a=1; b=5'b00000;  //135
       #10 a=1; b=5'b00100;  //145
       #10;
       $finish;
     end
 
     //property definition  
     property p;  
       @(posedge clk) a |-> $onehot(b);  
     endproperty  
     
     //calling assert property  
       a_1: assert property(p)  
           $info("Pass");  
         else  
           $info("Fail");  
 
     endmodule  

**Output:**

In below figure, a=1 at 15ns and only one bit of b is high(i.e b=00100). Hence, $info displayed Pass at 25ns.
At 75ns a=1 but two bits of b are high(i.e b=11000). Hence, $info displayed as Fail at 85ns.


![onehot](https://user-images.githubusercontent.com/110448382/194804121-320289a7-9ef5-4cdb-902c-ab73e87695b0.png)

                                   Figure.. $onehot method output

**Waveform Output:**


![onehot](https://user-images.githubusercontent.com/110448382/194814467-d2c23d81-f00e-4909-88ff-1b2da9eb4166.png)

                                   Figure.. $onehot waveform output

  
### $onehot0(expression) 
* checks only one bit of the expression can be high or none of the bits can be high on any given clock edge.

**Syntax:** 

`a_2: assert property( @(posedge clk) $onehot0(state) );  `

Assert statement a_2 checks that the bit vector “state” is zero one-hot.  

**Example:**

    module onehot0;  
     bit clk,a;  
     logic [4:0] b;  
 
     always #5 clk = ~clk; //clock generation  
 
     initial begin
           a=0; b=5'b00000;
       #15 a=1; b=5'b00100;  //15
       #10 a=0; b=5'b01000;  //25
       #10 a=1; b=5'b01000;  //35
       #10 a=0; b=5'b01000;  //45
       #10 a=1; b=5'b10000;  //55
       #10 a=0; b=5'b10000;  //65
       #10 a=1; b=5'b11000;  //75
       #10 a=0; b=5'b01100;  //85
       #10 a=1; b=5'b01100;  //95
       #10 a=0; b=5'b01000;  //105
       #10 a=1; b=5'b11100;  //115
       #10 a=0; b=5'b01000;  //125
       #10 a=1; b=5'b00000;  //135
       #10 a=1; b=5'b00100;  //145
       #10;
       $finish;
     end
 
     //property definition  
     property p;  
       @(posedge clk) a |-> $onehot0(b);  
     endproperty  
     
     //calling assert property  
       a_1: assert property(p)  
           $info("Pass");  
         else  
           $info("Fail");  
 
     endmodule  

**Output:**

In below figure, a=1 at 15ns and only one bit of b is high(which is allowed in $onehot0). Hence, $info displayed Pass at 25ns.
At 75ns a=1 but two bits of b are high (which is not allowed in $onehot0). Hnece, $info displayed as Fail at 85ns.


![onehot0](https://user-images.githubusercontent.com/110448382/194804137-f8be0421-9e90-4b95-9ccb-088e9b6dc981.png)

                                   Figure.. $onehot0 method output

**Waveform Output:**


![onehot0](https://user-images.githubusercontent.com/110448382/194814533-6fae8f09-ea1a-4c8c-8c6f-5a6e002c4305.png)

                                   Figure.. $onehot0 waveform output


 
### $isunknown(expression) 
* checks if any bit of the expression is X or Z.  

**Syntax:**

`a_3: assert property( @(posedge clk) $isunknown(bus) ) ;  `

Assert statement a_3 checks if any bit of the vector “bus” is X or Z.  

**Example:**

    module isunknown;  
     bit clk,a;  
     logic [4:0] b;  
 
     always #5 clk = ~clk; //clock generation  
 
     initial begin
           a=0; b=5'b00000;
       #15 a=1; b=5'b001x0;  //15
       #10 a=0; b=5'b01000;  //25
       #10 a=1; b=5'b010z0;  //35
       #10 a=0; b=5'b01000;  //45
       #10 a=1; b=5'b10xz0;  //55
       #10 a=0; b=5'b10000;  //65
       #10 a=1; b=5'bxxxxx;  //75
       #10 a=0; b=5'b01100;  //85
       #10 a=1; b=5'bzzzzz;  //95
       #10 a=0; b=5'b01000;  //105
       #10 a=1; b=5'b10100;  //115
       #10 a=0; b=5'b01000;  //125
       #10 a=1; b=5'b10000;  //135
       #10 a=1; b=5'b00100;  //145
       #10;
       $finish;
     end
 
     //property definition  
     property p;  
       @(posedge clk) a |-> $isunknown(b);  
     endproperty  
     
     //calling assert property  
       a_1: assert property(p)  
           $info("Pass");  
         else  
           $info("Fail");  
 
     endmodule  

**Output:**

In below figure, a=1 at 15ns and one bit of b is unknown(i.e x). Hence, $info displayed Pass at 25ns.
At 115ns a=1 but none of the bits of b are unkown. Hence, $info displayed Fail at 125ns.


![isunknown](https://user-images.githubusercontent.com/110448382/194804161-3e0a51e4-20ba-4aeb-8f7d-0f3a4cdd95b5.png)

                                   Figure.. $isunknown method output

**Waveform Output:**


![isunknown](https://user-images.githubusercontent.com/110448382/194814578-76c3ed76-fdf5-4f0a-96d9-517783e29318.png)

                                   Figure.. $isunknown waveform output


### $countones(expression)  
* counts the number of bits that are high in a vector. 

**Syntax:**

`a_4: assert property( @(posedge clk) $countones(bus)> 1 );` 

Assert statement a_4 checks that the number of ones in the vector “bus” is greater than one.


**Example:**

    module countones;  
     bit clk,a;  
     logic [4:0] b;  
 
     always #5 clk = ~clk; //clock generation  
 
     initial begin
           a=0; b=5'b00000;
       #15 a=1; b=5'b001x0;  //15
       #10 a=0; b=5'b01000;  //25
       #10 a=1; b=5'b11011;  //35
       #10 a=0; b=5'b01000;  //45
       #10 a=1; b=5'b10xz0;  //55
       #10 a=0; b=5'b10000;  //65
       #10 a=1; b=5'bxxxxx;  //75
       #10 a=0; b=5'b01100;  //85
       #10 a=1; b=5'bzzzzz;  //95
       #10 a=0; b=5'b01000;  //105
       #10 a=1; b=5'b11110;  //115
       #10 a=0; b=5'b01000;  //125
       #10 a=1; b=5'b10000;  //135
       #10 a=1; b=5'b00100;  //145
       #10;
       $finish;
     end
 
     //property definition  
     property p;  
       @(posedge clk) a |-> ($countones(b) == 4);  
     endproperty  
     
     //calling assert property  
       a_1: assert property(p)  
           $info("Pass");  
         else  
           $info("Fail");  
 
     endmodule  

**Output:**

in below figure, a=1 at 15ns but one of the bits of b is unknown. Hence, $info displayed Fail at 25ns.
At 135 a=1 and one of the bits of b is high. Hence, $info displayed Pass at 145ns.


![countones](https://user-images.githubusercontent.com/110448382/194804182-16e883e6-0c10-48d2-b833-a23498f9de45.png)

                                   Figure.. $countones method output

**Waveform Output:**


![countones](https://user-images.githubusercontent.com/110448382/194814614-f625ae3e-bdb7-45ce-a371-09269ec71eb7.png)

                                   Figure.. $countones waveform output  


---
