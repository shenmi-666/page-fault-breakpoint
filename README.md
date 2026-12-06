# page-fault-breakpoint
Modify memory page permissions in Frida. When an address within this page is read by a function, a segmentation fault signal is triggered and caught. The exception context is then retrieved from the captured information to obtain all registers at the PC, implementing a page-fault breakpoint.
