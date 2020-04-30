# Vacuum garage

## Hardware
This is the hardware i used for this project.

* [Actuator 12v 100mm stroke](https://www.aliexpress.com/item/4000303591487.html?spm=a2g0s.9042311.0.0.2b7a4c4d09olNv) 
* [Motor controller L298N](https://www.aliexpress.com/item/4000502293663.html?spm=a2g0s.9042311.0.0.2b7a4c4d09olNv)
* [Wifi controller D1 mini](https://www.aliexpress.com/item/4000691470261.html?spm=a2g0s.9042311.0.0.2b7a4c4d09olNv)
* [Push relase button](https://www.aliexpress.com/item/4000668820691.html?spm=a2g0s.9042311.0.0.2b7a4c4d09olNv)
* 12v power supply
* [IKEA Hinge](https://www.ikea.com/se/sv/p/utrusta-gangjaern-litet-foer-horisontell-doerr-vit-60204650/)
* 3D printed parts
* Some pieces of wood
* Electrical wires

## Electrical wiring
![](https://github.com/r1kkie/HomeAssistant/blob/master/Documentation%20Pictures/Vacuum%20garage/Vacuum_garage_wireing.png)

## Assembly
I built a frame for easy assembly and installation to just slide the whole thing under the closet.

![](https://raw.githubusercontent.com/r1kkie/HomeAssistant/master/Documentation%20Pictures/Vacuum%20garage/Installation_overview.jpg)

## ESPhome
This is the code for the garage door and upload to the d1 mini

`esphome:`
  `name: vacuum_garage`
  `platform: ESP8266`
  `board: d1_mini`

`wifi:`
  `ssid: "your_wifi_ssid"`
  `password: "your_password"`

  `# Enable fallback hotspot (captive portal) in case wifi connection fails`
  `ap:`
    `ssid: "Vacuum Garage Fallback Hotspot"`
    `password: "your_password"`

`captive_portal:`

`# Enable logging`
`logger:`

`# Enable Home Assistant API`
`api:`
  `password: "your_api_password"`

`ota:`
  `password: "your_api_password"`

`output:`
  `- platform: gpio`
    `id: 'win_1'`
    `pin: D1`
  `- platform: gpio`
    `id: 'win_2'`
    `pin: D2`

`switch:`
  `- platform: output`
    `name: "win1"`
    `output: 'win_1'`
    `id: win1`
  `- platform: output`
    `name: "win2"`
    `output: 'win_2'`
    `id: win2`

`cover:`
  `- platform: template`
    `name: "Garage Control"`
    `id: win_open`
    `optimistic: true`
    `open_action:`
      `- switch.turn_off: win1`
      `- switch.turn_on: win2`
      `- delay: 30s`
      `- switch.turn_off: win2`
    `close_action:`
      `- switch.turn_off: win2`
      `- switch.turn_on: win1`
      `- delay: 30s`
      `- switch.turn_off: win1`
    `stop_action:`
      `- switch.turn_off: win2`
      `- switch.turn_off: win1`

`binary_sensor:`
  `- platform: gpio`
    `pin: D3`
    `name: "Garage Control Button"`
    `filters:`
      `invert:`
    `on_press: `
      `then:`
        `- lambda: |`
            `if (id(win_open).state == cover::COVER_OPEN) {`
              `if (id(win1).state){`
                `// window is opening`
                `id(win_open).stop();`
              `} else {`
                `// window is open and not moving`
                `id(win_open).close();`
              `}`
            `} else {`
              `if (id(win2).state){`
                `// window is closing`
                `id(win_open).stop();`
              `} else {`
                `// win is closed and not moving`
                `id(win_open).open();`
              `}`
            `}`

And thats all.