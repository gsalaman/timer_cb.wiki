For details on the timer register internals, click [HERE](https://github.com/gsalaman/timer_cb/wiki/ATMEGA-238-Timer-register-summary)  

This library uses timer2 to allow for function callbacks to happen after a given delay.  This is incompatable with any calls to **tone()**

The current iteration of this library only allows *ONE* outstanding callback at a given time.

# To use:  
1) include "timer_cb.h"

2) Define your callback function, making sure it takes no parameters and returns void.  Remember that this callback will be running in INTERRUPT context, and therefore should be as lightweight as possible.  Serial commands and XBee commands will not work from inside this function.

3) Register the callback you created in (2) above by calling timer_cb_reg with the desired expire time (in ms).  This function will return a 0 on success...any other return value indicates a failure. 

# Example
`void my_callback( void )`  
`{`  
`  // do something lightweight`  
`}`  

`...`  

`// set our callback to fire after 2 seconds`  
`if (timer_cb_reg(mycallback, 2000))`  
`{`  
`  serial.println("Bad error!");`  
`}`  


