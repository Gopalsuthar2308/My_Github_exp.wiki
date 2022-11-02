**Example**


**Code snippet**

**Sequence class**

       class sequence1 extends uvm_sequence#(transaction);
       `uvm_object_utils(sequence1)
        transaction trans;

       function new(string name = "sequence1");
       super.new(name);    
       endfunction

       virtual task body();
       begin

       //creating an item
 
       trans = transaction::type_id::create("trans");
 
       //call the start_item task which will send the object to driver
       start_item(trans);
 
       `uvm_info("Sequence","start_item() function call done",UVM_NONE);
 
       //randomizing
       assert(trans.randomize());
       `uvm_info("Sequence",$sformatf("randomised value, a:%0d , b:%0d" ,trans.a,trans.b), UVM_NONE);
 
       //call finish_item method so that sequence waits untill the driver
       //lets the sequencer know that this item has finished
       finish_item(trans);
       `uvm_info("Sequence","finish_item() function call done",UVM_NONE);

         
        end
        endtask

        endclass

**Driver class**

       class driver extends uvm_driver#(transaction);
       `uvm_component_utils(driver)
       transaction trans;

       function new(input string name = "DRV", uvm_component parent);
       super.new(name,parent);
       endfunction

       virtual task run_phase(uvm_phase phase); 
       trans = transaction::type_id::create("trans");
       forever begin
       `uvm_info("Driver", "Waiting for data from sequencer", UVM_NONE);
       
       //get an item from sequencer using get_next method
       seq_item_port.get_next_item(req);
       `uvm_info("Driver", $sformatf("Start driving data, a : %0d b:%0d", req.a, req.b), UVM_NONE);

       //call the item_done method to send the request item back to sequencer
       seq_item_port.item_done();     
       `uvm_info("Driver", $sformatf("Finish driving data, a : %0d b:%0d", req.a, req.b), UVM_NONE);
     
       end
       endtask

       endclass


**Output**

Below figure shows the output of Driver sequence handshake mechanism using start_item and finish_item methods inside sequence class.  

![get_next1](https://user-images.githubusercontent.com/110443214/199060068-fda57227-0de5-4c64-a918-55a3bf7fab0d.png)

                                 Figure.8.Output of sequence driver handshake mechanism using get_next and item_done