## My solution to control my old receiver that I control with an IR blaster.

Important note: This solution is the best i have come up with, its only gonna be a one way communication and possibility to get out of sync. However I have found it to be very reliable and that enough for me.

 Create an input_slider in your Home Assistant configuration.

`input_number:`
  `volume_control:`
    `name: Volume`
    `min: -50`
    `max: -30`
    `step: 1`