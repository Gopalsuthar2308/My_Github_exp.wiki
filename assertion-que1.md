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
![Same1](https://user-images.githubusercontent.com/110448382/221415049-6b1028a5-2d5a-4c63-8539-5b2458e7f7f0.png)


**waveform:**
![Same](https://user-images.githubusercontent.com/110448382/221415075-75709cec-2951-474d-99f3-e0b89d67c6b2.png)



**case 2: o_ovf high before i_ovf**  

In this case start bit high @ 35, after o_ovf fell @ 175, after o_ovf high @ 205 but i_ovf high @ 215 so it will fail @ 205 check output and waveform, 
 
**output:**
![o_before1](https://user-images.githubusercontent.com/110448382/221415096-8f068ddf-06b5-4cec-8bbc-8a7932e2f87a.png)


**waveform:**
![o_before](https://user-images.githubusercontent.com/110448382/221415111-d32cc532-03a2-44ca-8968-2c91890eb79b.png)



**case 3: o_ovf felling after range**  

In this case start bit high @ 35, after o_ovf felling after range @ 245 so it will fail @ 225 because it will check till 20 cycle only check output and waveform, 
 
**output:**
![after_range1](https://user-images.githubusercontent.com/110448382/221415171-64d20761-b1a0-499b-be35-b9afb4f2b135.png)


**waveform:**
![after_range](https://user-images.githubusercontent.com/110448382/221415186-973f677e-1865-4003-b96d-e20b5a754db7.png)


**case 4: i_ovf high before o_ovf**  

In this case start bit high @ 35, after o_ovf fell @ 125, after o_ovf high @ 175 but same cycle i_ovf not transition high so it will fail @ 175 check output and waveform, 
 
**output:**
![i_before1](https://user-images.githubusercontent.com/110448382/221415201-2327801a-ab1b-49b2-bc21-bcb8cf186440.png)


**waveform:**
![i_before](https://user-images.githubusercontent.com/110448382/221415206-ceb9b7bb-721b-4ea8-8991-625c1dd5d2ad.png)
