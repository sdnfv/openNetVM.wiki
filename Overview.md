This page answers common questions about OpenNetVM's Architecture.

## Does OpenNetVM use Virtual Machines?
Not anymore!  Originally, the platform was designed to run KVM-based virtual machines. However, now we use regular processes for NFs, which can be optionally deployed inside containers.  The name has been kept for historical reasons.

## What are the system's main components?
An OpenNetVM host runs the Manager plus one or more Network Functions.

The OpenNetVM manager has a minimum of three threads:
  - The [RX Thread(s)](https://github.com/sdnfv/openNetVM/blob/46bbc962a0ef2ddfd774a7fda798f9ea92b7b116/onvm/onvm_mgr/main.c#L182) receives packets from the NIC and deliver them to the first NF in a chain. By default there is only 1 RX thread, but this can be changed with the `ONVM_NUM_RX_THREADS` macro in [onvm_init.h](https://github.com/sdnfv/openNetVM/blob/46bbc962a0ef2ddfd774a7fda798f9ea92b7b116/onvm/onvm_mgr/onvm_init.h#L96) 
  - The [TX Thread(s)](https://github.com/sdnfv/openNetVM/blob/46bbc962a0ef2ddfd774a7fda798f9ea92b7b116/onvm/onvm_mgr/main.c#L217) retrieves packets after NFs finish processing them, and sends them out the NIC. If you have multiple NIC ports you may need to increase the number of TX threads in the manager command line arguments.
  - The [Master Stats Thread](https://github.com/sdnfv/openNetVM/blob/46bbc962a0ef2ddfd774a7fda798f9ea92b7b116/onvm/onvm_mgr/main.c#L77) detects when new NFs start and helps initialize them. It also periodically prints out statistics.
  - (Optional) The [Wakeup Thread(s)](https://github.com/sdnfv/openNetVM/blob/46bbc962a0ef2ddfd774a7fda798f9ea92b7b116/onvm/onvm_mgr/main.c#L280) is used if shared CPU mode is enabled with the `-c` argument. The thread checks whether any sleeping NFs have received packets and wakes them with a semaphore. This allows NFs to share CPUs without constantly polling for packets.

Network functions are typically a single thread with two portions:
  - nflib provides the library functions to interact with the Manager. When NFs start they typically call `onvm_nflib_run` to start the main run loop.
  - When packets arrive for the NF, the nflib run loop will execute the NF's packet handler function. This should contain the application logic for the NF.
  - Alternatively, NFs can use the Advanced Ring mode to have direct access to their incoming packet queues, allowing for more complex execution models.
  - The `onvm_nflib_scale` API can be used for NFs that require multiple threads. The Manager views each scaled thread as a distinct NF with its own packet queues.
  - See the [NF API page](/sdnfv/openNetVM/wiki/NF-API) for more details.

## Where are packets first received?

## How do NFs process packets?

## What actions can NFs perform?

## How do packets move between network functions?
When a network function is instantiated, a [struct onvm_nf](https://github.com/sdnfv/openNetVM/blob/master/onvm/onvm_nflib/onvm_common.h#L261) structure is created alongside it. Along with important pieces of network function specific values, it also contains a ring buffer to store packets. The important field values involving NF to NF communication are the `rx_ring` and the `nf_tx_mgr` data structures.

If a network function wishes to send a packet to another network functions rx_ring, it must modify the packets metadata within the sending network functions `packet_handler`. The [onvm_pkt_meta](https://github.com/sdnfv/openNetVM/blob/master/onvm/onvm_nflib/onvm_common.h#L108) allows for this metadata implementation, which allows the [main network function loop](https://github.com/sdnfv/openNetVM/blob/master/onvm/onvm_nflib/onvm_nflib.c#L557) to understand what to do next with the packet (drop, send to another NF, or send out of the system). 

An example of this process can be seen in the [simple_forward](https://github.com/sdnfv/openNetVM/blob/master/examples/simple_forward/forward.c#L162) network function.
Here, the packet_handler receives a packet and proceeds to modify its corresponding meta-data. `meta->destination` must be set to `ONVM_NF_TONF` along with the destination (service ID) of the intended recipient. Upon completion, the main network function loop will enqueue the packets onto the recipient network functions `rx_ring`.
 


## How are packets sent out of the server?