
## The Build Components

### 1.   [Raspberry Pi](http://amzn.to/2p33SWt)

<div>
  <img src="https://github.com/hamsterguard/test/blob/master/image/Rasp-1.jpg" height="250" title=“RedOutdoorweater” alt=“Our red outdoor sweaters are on sale now!” class="inactiveLink">
  <img src="https://github.com/hamsterguard/test/blob/master/image/Mouse-1.jpg" height="250" >
</div>

This is the main component of the project, and the first item to setup in this build. A basic Raspberry Pi installation is required. You can follow this 
[tutorial by instructables](http://amzn.to/2pM6FQZ) for suggestions on how to set it up, or alternatively, you can purchase a SD Card with the NOOBS OS already [pre-installed](http://amzn.to/2pM6FQZ).<br>
	If your Raspberry Pi does not come with a wireless adaptor module already built in, you can buy an external wireless adaptor here [Amazon](http://amzn.to/2q5fYyb) and set it up by following the instructions [here](http://raspberrypihq.com/how-to-add-wifi-to-the-raspberry-pi/).<br>
	Ensure that your Raspberry Pi is functional before moving on as we will use the raspberry pi to test the next components. For this example, after completing the Raspberry Pi installation setup, we will be accessing the Pi via ssh, and therefore will not need the keyboard, mouse, or monitor. [Here are some instructions for setting up ssh access to your Raspberry Pi](http://bit.ly/2peULxJ). 
	For portability and testing, we used an USB battery charger to power the Raspberry Pi. If this build is expected to be left on for most of the day, we recommend powering the Pi will a wall charger or a [high capacity battery charger] (http://amzn.to/2pfcFAs) around 100 000mah.
	Your Raspberry Pi will look like this, and the notice the empty GPIO pins [Pic] [Pic]


<div>
  <img src="https://github.com/hamsterguard/test/blob/master/image/Rasp-1.jpg" height="250" >
  <img src="https://github.com/StormPizza/Door-Unlocker/blob/master/images-videos/GPIO%203%20-%20v1.png" height="250" title=“GPIO Pins” alt=“Empty Set of GPIO”>
</div>

***

### 2. [LED](http://amzn.to/2q5zLh9)

<div>
  <img src="https://github.com/hamsterguard/test/blob/master/image/Led-1.jpg" height="180" width="340">
  <img src="https://github.com/hamsterguard/test/blob/master/image/Resist-1.jpg" height="180" width="340">
</div>

<div>
	The LED will be used here as an indicator to let you know when the RFID reader is active and ready to read. The LED and resistor can be found in nearly any electronics shop, and it is included in most raspberry pi kits. It is not advisable to buy them by themselves, but if you happen to be missing some, you can look into buying [supplementary kits](http://amzn.to/2q5zLh9) to make up for it. You will probably be able to re-use some of the other parts in these kits for future projects. 
See this tutorial on testing the LED on the Raspberry Pi [Link], and when you feel comfortable with using the LED, connect the LED and a 110ohm resistor [Link] [amazon], in shown the arrangement below [Pic]. 
</div>

<div>
  <img src="https://github.com/hamsterguard/test/blob/master/image/LED_plug.jpg" height="250">
  <img src="https://github.com/StormPizza/Door-Unlocker/blob/master/images-videos/GPIO%203%20-%20v1.png"  height="250" title=“GPIO Pins” alt=“Empty Set of GPIO”>
</div>

### 3. RFID Reader [Amazon]

<div>
  <img src="https://github.com/hamsterguard/test/blob/master/untitled23.gif" height="180" width="340">
  <img src="https://github.com/hamsterguard/test/blob/master/untitled23.gif" height="180" width="340">
</div>

<div>
	The RFID Reader [Amazon] will be there to detect access cards or fobs and trigger the mechanism. See the instructions to use the RFID Reader [Link]. 
	You will need to also enter into the terminal the following:
		$ sudoasd asd
		$ sudo asd asd
	Connect the RFID Reader to the Raspberry Pi in the arrangement shown [Pic]
</div>

### 4. Servo Motor [Amazon]

<div>
  <img src="https://github.com/hamsterguard/test/blob/master/untitled23.gif" height="180" width="340">
  <img src="https://github.com/hamsterguard/test/blob/master/untitled23.gif" height="180" width="340">
</div>

<div>
	The two servo motors are here to move the unlocker arm and the lock gripper. See this tutorial as an example of how to use your servo motor [Link]. For this example build, we will be using pigpiod to manage the two servo motors. Install instructions pigpiod [Link].
	Connect the motors with the additional battery pack to the Raspberry Pi. The battery pack is to provide power to the servo motor so that the servo motors don't impose too large a drain on the Pi. They are somewhat optional, but I bought mine here [Amazon][Amazon].
	For flexibility of testing and ease of labelling, I added extra wires [Amazon] to extend the reach of the servo, but this is optional. IF you do choose to buy additional cables, you can link up all of the Ground GPIO pins to provide a central point to access. Your arrangement will look like this [Pic] 
</div>

### 5. Stand and Gripper

<div>
  <img src="https://github.com/hamsterguard/test/blob/master/untitled23.gif" height="180" width="340">
  <img src="https://github.com/hamsterguard/test/blob/master/untitled23.gif" height="180" width="340">
</div>

<div>
	The structure of the stand is the most difficult to describe, because it is modelled according to the shape of the door I was testing on.
	It primarily comprises of 3 portions, the backboard, the offsetter, the hinge, the swivel arm, the gripper. The backboard is made of cardboard, 2 layers, behind it, command adhesives were applied to stick it to the door. 
The offsetter are pieces of wood that raise the servo motor and hinge off away from the backboard to match the protruding depth of the deadbolt handle. My set was put assembled from leftover wood and cardboard with measurements that sport very amenable and high tolerances.
	The top servo motor pivots the arm over a regular 2" door hinge [Amazon]. The bolts, screws, and other fasteners were bought from a dollar-store. They are not expected to carry much weight unless you place additions to the arm. Zipties [Amazon] were also used to fasten the servo motors to the wooden pieces.
	The twisting gripper was fashioned from about 3 small layers of foamboard [Amazon], held in place with a cardboard and secured to the servo arm with screws.

</div>

### 6. Python Script

<div>
  <img src="https://github.com/hamsterguard/test/blob/master/untitled23.gif" height="180" width="340">
  <img src="https://github.com/hamsterguard/test/blob/master/untitled23.gif" height="180" width="340">
</div>

<div>
	Add the following files.
</div>
