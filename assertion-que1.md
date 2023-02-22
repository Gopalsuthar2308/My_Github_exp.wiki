    module asertion_ex;
      bit clk,start,o_ovf,i_ovf;
  
      always #2 clk = ~clk; //clock generation
  
      initial begin
            start=0; i_ovf=0; o_ovf=1;
        #6  start=0; i_ovf=0; o_ovf=1;  //6  
        #6  start=1; i_ovf=0; o_ovf=1;  //12
        #10 start=0; i_ovf=0; o_ovf=0;  //22
        #10 start=0; i_ovf=0; o_ovf=0;  //32
        #10 start=0; i_ovf=0; o_ovf=0;  //42
        #10 start=0; i_ovf=0; o_ovf=0;  //52
        #10 start=0; i_ovf=1; o_ovf=1;  //62
        #10 start=0; i_ovf=0; o_ovf=0;  //72
        #10 start=0; i_ovf=0; o_ovf=0;  //82
        #10;
        $finish;
      end

      // property definition
      property p;
        @(posedge clk) start |-> ##[2:20] (!o_ovf)[*1:$] 
    			   	 ##[0:$] (i_ovf && $rose(o_ovf));
      endproperty 
  
     //calling assert property
       a_1: assert property(p)
         $info("pass");
         else
          $info("fail");
    
      //wave dump
      initial begin 
        $dumpfile("dump.vcd"); $dumpvars;
      end
    endmodule


If start bit is high then it will check o_ovf within range 2 to 20, if o_ovf is low then it will consecutive repetition o_ovf low value, if i_ovf is high then check o_ovf is transitions high or not using $rose.

**output:**

![assrt_q1_out](https://user-images.githubusercontent.com/110448382/220461850-bb6f6d38-6c6a-4522-822f-c1e648808f74.png)


**waveform:**

![assrt_q1_wave](https://user-images.githubusercontent.com/110448382/220461918-81c2b9cf-1354-43e0-abf2-fcd79e674a12.png)


**EDA link:**

https://www.edaplayground.com/x/rbs_