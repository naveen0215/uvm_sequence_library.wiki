# SEQUENCE LIBRARY :




UVM provides a class for randomly creating and running sequences. This class is called `uvm_sequence_library.` The `uvm_sequence_library` class is generally inherited from `uvm_sequence`, from this we can know that sequence library is also similar to a sequence. We can define multiple derived test sequences in a program and this is merged into a single test sequence which increases the random nature of execution. Such merging can be achieved by using `uvm_sequence_library`.  
The `uvm_sequence_library` also provides control to user in terms of sequence selection logic and which sequences to be executed prior to any other sequences. You can ever order the sequence items and can even remove the irrelevant sequence items.    

## 1. Sequence Registration Inside Sequence Library : 

Sequences can be registered with a sequence library either by using a macro or function calls. To register a sequence(s) with every instance of a particular type of sequence library, the `add_typewide_sequence()` is used.    
Code snippets for multiple uvm components and objects are shown below.  


**1. Calling “add_typewide_sequence” from sequence library:**


       class my_seq_lib extends uvm_sequence_library #(my_packet);
           . . .
           function new(string name = "my_seq_lib");
           . . .
              add_typewide_sequence(my_seq::get_type());
              add_typewide_sequence(my_seq2::get_type());
           endfunction
          . . .
        endclass: my_seq_lib

**2. Calling “add_sequence” from testcase:**

           class my_test extends uvm_test;
            . . .

                 virtual function void build_phase(uvm_phase phase);
                  . . .
                       seq_lib.add_sequence(my_seq::get_type());
                       seq_lib.add_sequence(my_seq2::get_type());
                  endfunction: build_phase
              . . .
            endclass  

****3. Calling “`uvm_add_to_seq_lib” from testcase:****

                class my_test extends uvm_test;

               `uvm_add_to_seq_lib(my_seq, my_seq_lib)
              `uvm_add_to_seq_lib(my_seq2, my_seq_lib)
               . . .
                
               endclass    


**4. Calling “add_typewide_sequences” from sequence library:**

                   class my_seq_lib extends uvm_sequence_library #(my_packet);
                    . . .
                        function new(string name = "my_seq_lib");
                         . . .
                            add_typewide_sequences({my_seq::get_type(),
                             my_seq2::get_type()});
                         endfunction
                     . . .
                     endclass: my_seq_lib  

**5. Calling “add_sequences’ from testcase:**

                          class my_test extends uvm_test;
                             . . .

                              virtual function void build_phase(uvm_phase phase);
                                 . . .
                                 seq_lib.add_sequences({my_seq::get_type(),
                                 my_seq2::get_type()});
                              endfunction: build_phase
                             . . .
                          endclass    

## 2. Sequence Library Controls :   

Library behavior is controlled by properties.   
1. min_random_count : Lower constraint for random number (default 10).
2. max_random_count : Upper constraint for random number (default 10).

**Selection mode:**  
* **Syntax : **` uvm_sequence_lib_mode selection_mode` 
It specifies the mode or the order in which the sequences to be executed.   
   


1. Select rand : The index variable that is randomized to select the next sequence to execute when in `UVM_SEQ_LIB_RAND` mode.  
2. Select randc : The index variable that is randomized to select the next sequence to execute when in `UVM_SEQ_LIB_RANDC` mode.  
3. select sequence : Generates an index used to select the next sequence to execute.  Overrides must return a value between 0 and max, inclusive.  Used only for `UVM_SEQ_LIB_USER` selection mode.     
4. Select item : Generates data items only, no sequence is executed by using `UVM_SEQ_LIB_ITEM` mode.   




    






 





