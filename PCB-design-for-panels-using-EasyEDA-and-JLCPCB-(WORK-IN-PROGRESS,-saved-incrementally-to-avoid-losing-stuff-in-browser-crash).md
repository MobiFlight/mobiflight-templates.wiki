So, this tutorial is not affiliated with JLCPCB (that also develops the EasyEDA online pcb design tool) - EasyEDA just happened to be something that was easy to learn, and you can basically just add the designed board to your shopping cart from the app. So, very convenient, and also pretty affordable - especially if you order 10 boards and share with others in the community.

Sharing your pcb and associated panel designs in [mobiflight-panels](https://github.com/Mobiflight/mobiflight-panels) is encouraged, it would be a pretty sweet goal to have a fully open source / open hardware design for a full simulator for each aircraft type. We can make it happen when we work together - and how many different designs does the world need for a home cockpit Airbus Flight Control Unit? 😸 

## Design workflow

### Panel layout

It all starts from the idea - or actual aircraft panel. A great way to design your sim panel is by using the [mobiflight panel template](https://github.com/Mobiflight/mobiflight-templates) and Inkscape. This is your first draft, lets put it aside, we'll need this later.

For this tutorial, we'll do the Citation CJ4 Engine "Run/stop" panel:

![image](https://user-images.githubusercontent.com/2587818/125517452-9e47e8a4-e07f-4ace-abe1-62af1e2d14f6.png)

It is very simple - it uses two buttons, with two leds each, and some lettering in the panel itself. This should be doable with an [Arduino Pro Micro](https://www.sparkfun.com/products/12640) (link goes to Sparkfun that designed the original, which might be a good choice to support the creation of open source hardware, though cheap clones on aliexpress also work. It has 16 I/O pins of which 5 can do PWM, so it should be just right for this, and the smaller footprint of the module makes things much easier - because we are doing things a bit differently - we'll be piggypacking the Arduino on the reverse side of the circuit board, essentially making a fully standalone USB panel.

![image](https://user-images.githubusercontent.com/2587818/125517847-03c132fa-46d9-46be-9885-53cbbeaebc40.png)

### Logical arrangement (schema)

Logically our panel has:

* Two push buttons
* Four leds (each button has two, wired individually)
* Backlighting for the panel lettering, but we'll try to cover that part in an upcoming sequel to this tutorial, so let's not worry about that now.

So, fairly simple wiring: Each of the two buttons are wired between ground (GND) and a data pin. Leds are connected similarly, but in series with a current limiting resistor to avoid burning them (Google for "led resistor calculator", or just use 330 ohm). This example has an Arduino Uno instead of Pro Micro, because Tinkercad only has Arduino Uno in the component library, but you should get the idea.

![image](https://user-images.githubusercontent.com/2587818/125521749-97e7d01c-1169-434f-9a67-a5ae703519f7.png)

Next we need to jump into EasyEDA to recreate the schematic there. Log in, and start the editor by clicking the "EasyEDA Designer" button on the top. Select File > New Project and name it something descriptive. Then 

