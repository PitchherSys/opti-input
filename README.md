# opti-input
A small application that does minor latency-focused tweaks to your keyboard and mouse.  
It works by finding the USB Controller(s) that your mouse and keyboard are on, then enabling MSI Mode on it, giving it the highest interrupt priority, and setting it to have one core affinity.  
This, of course, is at the cost of throughput. This should be a non-issue, though.  
The script now also changes the KeyboardDataQueueSize and MouseDataQueueSize to 50, but many devices can go lower than that.
