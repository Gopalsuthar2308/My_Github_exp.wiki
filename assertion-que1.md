    module assertion_test;

      logic clk;
      logic start,i_ovf,o_ovf;

      // CLock generation
      always
        #5 clk = ~clk;

      initial begin
        clk =0 ; start =0;
        i_ovf = 0;
        o_ovf = 1;

        //drive_ovf1(15);  //same time i_ovf & o_ovf high
        drive_ovf2(15);  //o_ovf high before i_ovf
        //drive_ovf3(22);  //o_ovf low after 20 cycles
        //drive_ovf4(10);  //o_ovf high after i_ovf
        #200 $finish();
      end
 
      property ovf_check;
        @(posedge clk) $rose(start) |-> o_ovf ##0 first_match(##[2:20] $fell(o_ovf))
    								##1 !o_ovf[*1:$] ##1 o_ovf ##0 $rose(i_ovf);
      endproperty: ovf_check
 
      OVF_CHECK : assert property (ovf_check)
    	            $display("OVF CHECK PASS @ %0t", $time);
    		    else
                      $error("OVF_CHECK failed @ %0t", $time);
  
      task drive_ovf1(int count);
        //sce -1
        repeat(2) begin
          @(posedge clk);
        end
        start <= 1;
 
        repeat(count) begin
          @(posedge clk);
        end
        o_ovf <= 0;

        repeat(3) begin
          @(posedge clk);
        end
        i_ovf <= 1;
        o_ovf <= 1;

      endtask: drive_ovf1
    
      task drive_ovf2(int count);
        //sce -2
        repeat(2) begin
          @(posedge clk);
        end
        start <= 1;
 
        repeat(count) begin
          @(posedge clk);
        end
        o_ovf <= 0;

        repeat(3) begin
          @(posedge clk);
        end
        o_ovf <= 1;
  
        repeat(2) begin
          @(posedge clk);
        end
        i_ovf <= 1;

      endtask: drive_ovf2
    
      task drive_ovf3(int count);
        //sce -3
        repeat(2) begin
          @(posedge clk);
        end
        start <= 1;
 
        repeat(count) begin
          @(posedge clk);
        end
        o_ovf <= 0;

        repeat(3) begin
          @(posedge clk);
        end
        i_ovf <= 1;
        o_ovf <= 1;

      endtask: drive_ovf3
    
      task drive_ovf4(int count);
        //sce -4
        repeat(2) begin
          @(posedge clk);
        end
        start <= 1;
 
        repeat(count) begin
          @(posedge clk);
        end
        o_ovf <= 0;

        repeat(3) begin
          @(posedge clk);
        end
        i_ovf <= 1;
          
        repeat(2) begin
          @(posedge clk);
        end
        o_ovf <= 1;

      endtask: drive_ovf4
    
      initial begin
        $dumpfile("dump.vcd");
        $dumpvars();
      end

    endmodule : assertion_test

In this code first it will check If start bit is high then same clock it will check o_ovf is high or not after it will check within range 2 to 20 o_ovf felling or nor using delay range and $fell, if o_ovf is fell then it will consecutive repetition check o_ovf is low, after any clock if o_ovf is high then check i_ovf is transitions high or not using $rose if both i_ovf and o_ovf is high at same clock then assertion is pass otherwise fail.

**case 1: i_ovf and o_ovf same cycle high**  

In this case start bit high @ 35, after o_ovf fell @ 175, o_ovf and i_ovf both high @ 205 so it will pass that cycle, check output and waveform, 
 
**output:**

**waveform:**


**case 2: o_ovf high before i_ovf**  

In this case start bit high @ 35, after o_ovf fell @ 175, after o_ovf high @ 205 but i_ovf high @ 215 so it throw failure @ 205 check output and waveform, 
 
**output:**

**waveform:**


**case 3: o_ovf felling after range**
 
**output:**

**waveform:**

**case 4: i_ovf high before o_ovf**
 
**output:**

**waveform:**


In this code firstly we were initiating the value 1 to the start and o_ouf both variables.  
then at 20 ns o_ouf we were made zero and this continuously went to 210 ns then we were making both variables of the i_ouf and o_outf
to 1.
we wrote 3 assertions sequences in there initiating the variable of the start,o_ouf, and i_ouf variables.
in the assertions property we were using nonoverlapping conditions in there we wrote conditions like after the start variable is high then 2ns to 20ns o_ouf also high and the i_ouf variable also follows the same as the o_ouf variable. like after 235ns assertions is passed.

**output:**

![assrt_q1_out](https://user-images.githubusercontent.com/110448382/220461850-bb6f6d38-6c6a-4522-822f-c1e648808f74.png)


**waveform:**

![assrt_q1_wave](https://user-images.githubusercontent.com/110448382/220461918-81c2b9cf-1354-43e0-abf2-fcd79e674a12.png)


**EDA link:**

https://www.edaplayground.com/x/rbs_