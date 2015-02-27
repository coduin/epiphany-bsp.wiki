> [Wiki](Home) ▸ **API Reference**

# Primitives

* [`bsp_init`](bsp_init) - Initializes the BSP system.
* [`bsp_begin`](bsp_begin) - Loads the BSP program and sets up.                            
* [`bsp_end`](bsp_end) - Finalizes the BSP program.                                          
* [`bsp_pid`](bsp_pid) - Returns the processor id.                                           
* [`bsp_nprocs`](bsp_nprocs) - Returns the number of processors available or in use.         
* [`bsp_sync`](bsp_sync) - Denotes the end of a superstep, performs all staged communication.
* [`bsp_push_reg`](bsp_push_reg) - Registers a new variable to the BSP system.                
* [`bsp_hpput`](bsp_hpput) - Unbuffered version of `bsp_put`, performed immediately.         
* [`bsp_time`](bsp_time) - Returns the elapsed (wall)time in seconds.                                          

***

### Primitives planned for future releases
* `bsp_put` - Sends data to another processor using registered variables.         
* `bsp_get` - Obtain data from another processor using registered variables
* `bsp_hpget` - Unbuffered version of `bsp_get`, performed immediately.
* `bsp_abort` - Aborts the execution with an error message
* `bsp_pop_reg` - Removes a variable from the top of the registration stack
* `bsp_set_tagsize` - Sets the tag size for message passing
* `bsp_get_tag` - Get the tag of the first message in the message passing queue
* `bsp_qsize` - Get the size of the message passing queue
* `bsp_send` - Sends a message to another core
* `bsp_move` - Obtain and remove the first message from the message passing queue

# EBSP Extensions

* [`ebsp_spmd`](ebsp_spmd) - Start the SPMD part on the Epiphany 
* [`ebsp_read`](ebsp_read) - Read from an Epiphany core to the host 
* [`ebsp_write`](ebsp_write) - Write from the host to an Epiphany core
* [`ebsp_message`](ebsp_message) - Uses `printf` syntax to output messages to stdout from an Epiphany core
* [`ebsp_set_sync_callback`](ebsp_set_sync_callback) - Set callback on `bsp_sync`
* [`ebsp_set_end_callback`](ebsp_set_end_callback) - Set callback at the end of `ebsp_spmd`