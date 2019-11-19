## My solution to control my old receiver that I control with an IR blaster.

Important note: This solution is the best i have come up with, its only gonna be a one way communication and possibility to get out of sync. However I have found it to be very reliable and that enough for me.

Create an input_number in your Home Assistant configuration.

```
input_number:
  volume_control:
    name: Volume
    min: -50
    max: -30
    step: 1
```
The rest will be done in Node-Red

Start by adding an event-state node and select your input_number as entity.
Next attach a debug node and connect them together, make sure to change the output in the debug node to show complete message. and use your slider to make it send its data to the debug node. 

The debug node will show all the data the event-state node sends out when we change the slider in home assistant.

![](https://raw.githubusercontent.com/r1kkie/HomeAssistant/master/Documentation%20Pictures/Node-Red%20controll%20dumb%20reciver/debug%20window.PNG)

The data we want is to take the new value and subtrack it with the previous value. We can find thos values under data-new_state-state and data-old_state-state.

Create a function node with this code and it will give you the increment value:
```
var newMsg = { payload: msg.data.new_state.state - msg.data.old_state.state };
return newMsg;
```
Next place a switch node to filter the positive output and the negative output in two different lanes. We do this bye having one row with ">0" and the next "<0". 

![](https://raw.githubusercontent.com/r1kkie/HomeAssistant/master/Documentation%20Pictures/Node-Red%20controll%20dumb%20reciver/Switch%20node.PNG)

In the positive lane put a change node, this node will set the right values for our resend node later.
What we wanna do is to set the resend node resend max count to our payload we got from our function node.
Type in resend_max_count and select set and we wanna change it to msg.payload.

![](https://raw.githubusercontent.com/r1kkie/HomeAssistant/master/Documentation%20Pictures/Node-Red%20controll%20dumb%20reciver/change%20node.PNG)

Now place a msg-resend node, put in a value of your choice for the interval, delay for every resend. Max count is not relevant due to our change node will change that value to the payload.

![](https://raw.githubusercontent.com/r1kkie/HomeAssistant/master/Documentation%20Pictures/Node-Red%20controll%20dumb%20reciver/resend%20node.PNG)

Attach a call service node to your resend node and call the service that sends the ir command to your receiver.

We can not just copy the same flow to the negative value, first we need to change the negative value to positive.
We do this with a function node with the below code:
```
msg.payload = msg.payload*-1
return msg;
``` 
After this function node use the same flow as for you positive number. 

![](https://raw.githubusercontent.com/r1kkie/HomeAssistant/master/Documentation%20Pictures/Node-Red%20controll%20dumb%20reciver/complete%20flow.PNG)

