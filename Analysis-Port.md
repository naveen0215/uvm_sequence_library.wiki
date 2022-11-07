Earlier we have seen TLM put() and get() methods which was having one-on-one connections that is either port-to-export or port-to-imp connections. whereas this analysis port are used for one-to many connections that is broadcast of transactions to any number of components or receivers(even if there is no receiver analysis port broadcasts the data). hence we can conclude it as analysis port may be connected to zero, one or many Analysis Exports.    


`uvm_analysis_port` :  Broadcast port

The uvm_analysis_port is a specialized TLM port which has non-blocking function, write(). The uvm_analysis_port calls an analysis_port.write(transaction) method to broadcast a transaction. A uvm_analysis_port can be connected to other uvm_analysis_ports, uvm_analysis_exports and uvm_analysis_imps.

`uvm_analysis_export` : Transfer port

The uvm_analysis_export is similar to a transfer‐point connection and it lies between the broadcasting uvm_analysis_port source and each uvm_analysis_imp termination point. uvm_analysis_export(s) can be viewed as a transfer port.

`uvm_analysis_imp` : Termination port

Each uvm_analysis_imp defines a `write() `method that is executed when the analysis port calls the write() method. In the parent environment, the analysis port gets connected to the analysis export of the desired components, such as coverage collectors and scoreboards in a typical UVM testbench.       

     

The uvm_analysis_port is a specialized TLM class which consists of a function write() and this can be used to transfer the data from where we need. This port also contains list of analysis exports and analysis implementations that are connected to it. Later by using the analysis_port.write() in one component we can broadcast the data to each connected exports.    
 
* **Syntax:**  

          class my_class_name extends uvm_component;   
                   .....   
                 uvm_analysis_port #(my_data) port_name;   
                   .....   
           endclass    

**Example:**

![analysis-port](https://user-images.githubusercontent.com/113417083/200236277-8a0a0352-f8c5-4201-b92a-26bb2ac1775a.gif)
  


