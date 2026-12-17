# date:16/12
# time spent:1.5hr
## description:
Today I started the schematic with the part where power comes in
The whole amp runs on 48 volts so this part had to be strong and safe
I added a fuse so if anything shorts the fuse blows instead of the board
Then I added a big transistor that stops the board from getting hurt if the power is plugged in backwards
A small diode keeps that transistor safe too
I put a surge protector diode across the input to catch any sudden spikes
After that I added big capacitors that store energy so the amp gets steady power when the music gets loud
At the end I split the power into two paths, one for each side of the amp chip, and each path got its own capacitors
## Images
<img width="501" height="111" alt="image" src="https://github.com/user-attachments/assets/fbad3385-aa4a-4aee-b10b-1be8646dd4ca" />
<img width="753" height="297" alt="image" src="https://github.com/user-attachments/assets/7edbe3e3-30df-4a83-9f96-a8f9fc1fa305" />
<img width="616" height="393" alt="image" src="https://github.com/user-attachments/assets/62ca2b2c-5e71-41fa-94c6-0f7be9c6f3d7" />
<img width="533" height="340" alt="image" src="https://github.com/user-attachments/assets/df359520-7401-4ac0-98e3-7d12c179783d" />

------

# date:16/12
# time spent:0.5hr
## description:
Now I worked on where the music enters the board
I added two RCA jacks for left and right and a normal 3.5mm AUX jack for a phone
Then I added a switch so I can pick RCA or AUX
I also added a small protection chip right next to the jacks
It stops static shocks from cables from damaging the parts behind it
It was a simple part but it felt good to see the music path starting to take shape
## Images
<img width="413" height="240" alt="image" src="https://github.com/user-attachments/assets/d3fac732-a8c8-4643-868a-b717533b94db" />
<img width="753" height="467" alt="image" src="https://github.com/user-attachments/assets/e0daebc9-527b-4d7d-84ae-76ee810f88d4" />
<img width="753" height="390" alt="image" src="https://github.com/user-attachments/assets/5f8f4c8d-03bf-434a-9477-c2fa7646eb5f" />

------

# date:16/12
# time spent:1.35hr
## description:
Now I added the volume knob, a double knob that turns left and right down together
After the knob the music goes into two small op amp chips
These chips get the music ready in the form the big amp chip likes best
I used very accurate resistors here so left and right sound the same
I added small capacitors to block unwanted noise and to stop the music from carrying any DC
Each op amp also got its own power capacitors and a middle voltage point so it works nicely on a single supply
This part took a while because I had to copy it for both channels and check every value
## Images
<img width="400" height="163" alt="image" src="https://github.com/user-attachments/assets/0775718d-5489-4e74-aa48-43a3f744fa1b" />
<img width="753" height="287" alt="image" src="https://github.com/user-attachments/assets/67951341-86c6-4bf9-84d4-a04a53947ae3" />
<img width="750" height="247" alt="image" src="https://github.com/user-attachments/assets/c6f558cf-fb80-4088-b01d-0f3bf6c06d7b" />
<img width="753" height="458" alt="image" src="https://github.com/user-attachments/assets/d5901b50-8178-4054-a8a9-46b9f5bc5401" />

------

# date:16/12
# time spent:1.65hr
## description:
Now was the big day because I added the main amp chip, the TPA3255
This chip does all the heavy work of driving the speakers
I put small capacitors right next to its power pins and bigger ones close by so it always has power ready
Each output got a small capacitor that helps the chip switch properly
I added two resistors, one sets how fast the chip switches and the other sets how much current it allows before it protects itself
I also added the heatsink to the schematic because this chip gets hot and needs to stay cool
## Images
<img width="753" height="151" alt="image" src="https://github.com/user-attachments/assets/eaf00936-14a5-43fa-a3cd-a4cc6eb6ee1f" />
<img width="753" height="459" alt="image" src="https://github.com/user-attachments/assets/fcd053c4-ad73-40bc-8823-72367c4211bd" />
<img width="753" height="400" alt="image" src="https://github.com/user-attachments/assets/4e9a3eb7-aca9-40a0-bd85-8abe757e73b5" />

------

# date:16/12
# time spent:1hr
## description:
Now I worked on what happens after the amp chip
The chip switches really fast so the output needs smoothing before it reaches the speakers
I added a coil and capacitors on every output to turn that fast switching back into clean music
I also added a small resistor and capacitor on each output to calm down any ringing
I did this four times because the amp has four outputs, two for each speaker
At the end I added two screw terminals so the speaker wires can be connected easily
## Images
<img width="753" height="199" alt="image" src="https://github.com/user-attachments/assets/da6bd540-9f60-418c-88bf-5eb8c2a7a099" />
<img width="753" height="196" alt="image" src="https://github.com/user-attachments/assets/78d4eeec-0ac7-4c37-9bc3-d1c683dc8d57" />
<img width="753" height="335" alt="image" src="https://github.com/user-attachments/assets/2c4169ca-7c6b-472c-8cf4-7356bb6dfdb7" />
<img width="486" height="442" alt="image" src="https://github.com/user-attachments/assets/70c97ece-87fd-46d3-a2cd-2e840f7bf74d" />

------

# date:16/12
# time spent:0.3hr
## description:
Now I added a few small things that make the amp easier to use
There is a red light that turns on if the amp stops because of a problem
There is a yellow light that turns on when the music is too loud or the chip is getting hot
Each light is switched on by a tiny transistor
I also added a reset circuit that waits a moment after power on so the amp starts gently
Then I added a push button to mute the amp or reset it after a problem
## Images
<img width="753" height="286" alt="image" src="https://github.com/user-attachments/assets/d5a39044-045e-4f5e-980a-24cf65d60d59" />
<img width="705" height="440" alt="image" src="https://github.com/user-attachments/assets/5aef516f-555c-445f-8065-8d9580f13c29" />

------

# date:16/12
# time spent:1.5hr
## description:
Now I finished the schematic with the small power supply
The amp chip and op amps cannot use 48 volts so I needed a lower voltage
First I added a small converter chip that brings the 48 volts down to about 14 volts
Then I added two regulator chips that turn that into a very clean and quiet 12 volts
Clean power matters a lot because any noise here can end up as hiss in the speakers
I set the output voltage using the pins on the regulator chip, which was a neat trick
With this done the whole schematic was complete and I was ready to start the PCB
## Images
<img width="675" height="475" alt="image" src="https://github.com/user-attachments/assets/a2562e79-c1aa-4eda-a61b-b9db1bc7dfc9" />
<img width="257" height="292" alt="image" src="https://github.com/user-attachments/assets/05bf3d20-0d42-41d0-8ff6-b4bd7d8d4f5d" />
<img width="272" height="440" alt="image" src="https://github.com/user-attachments/assets/cb17ea98-1483-4198-8091-e87f6bc2d04b" />
<img width="753" height="203" alt="image" src="https://github.com/user-attachments/assets/f0052f25-c2c7-4344-a9ac-c6f58270c4b1" />
<img width="753" height="419" alt="image" src="https://github.com/user-attachments/assets/51cbf7b3-d74d-4fe4-9d92-e378a35fb453" />

------

# date:17/12
# time spent:0.3hr
## description:
Today I moved from the schematic to the PCB
When I brought all the parts in they landed in one big messy pile
There were thin lines everywhere showing which parts need to connect
It looked confusing at first but it helped me see how much work was ahead
I started by thinking about where the noisy power parts and the quiet music parts should go
## Images
<img width="652" height="707" alt="image" src="https://github.com/user-attachments/assets/4446efc9-1528-4a66-a4a8-446d4680429a" />
<img width="282" height="495" alt="image" src="https://github.com/user-attachments/assets/ad533bb4-bef9-464e-be37-a989c162cf8c" />

------

# date:17/12
# time spent:1.43hr
## description:
Now I started placing the parts in small groups
I lined up the four output coils and their capacitors in a neat row next to the speaker connectors
I placed the volume knob at the edge so it is easy to reach
I added mounting holes so the board can be screwed into a case
I also grouped the big power capacitors close to where the power is needed
Working group by group made the board much easier to handle
## Images
<img width="282" height="495" alt="image" src="https://github.com/user-attachments/assets/ab7ae038-1edd-4449-8bf3-21b2afdbb464" />
<img width="658" height="235" alt="image" src="https://github.com/user-attachments/assets/b8d6feb8-408b-4234-9496-12f682192102" />
<img width="330" height="303" alt="image" src="https://github.com/user-attachments/assets/730103e3-ba6e-4713-9266-dac21b416d15" />
<img width="390" height="778" alt="image" src="https://github.com/user-attachments/assets/8bc94ed0-50d3-4714-942f-67438000026f" />
<img width="737" height="572" alt="image" src="https://github.com/user-attachments/assets/60222709-3458-4328-9ed2-54b36d11a399" />

------

# date:17/12
# time spent:1.25hr
## description:
Now I put all the groups together on the full board
The music inputs went on the left side and the power and speaker parts went on the right side
I kept the main amp chip in the middle so everything can reach it with short paths
I left space around the chip for the heatsink
All the parts were in place and only the thin guide lines were left to turn into real wires
## Images
<img width="708" height="527" alt="image" src="https://github.com/user-attachments/assets/b1e7bd7c-e4da-40f8-9cb1-43e6c6c38c4c" />

------

# date:17/12
# time spent:2.89hr
## description:
Now I drew the actual copper wires between the parts
The power and speaker wires carry a lot of current so I made them really thick
The small signal wires stayed thin and short
Then I filled the empty areas with copper connected to ground
This helps with noise and also helps the board get rid of heat
I also added the two holes for screwing the heatsink down over the amp chip
## Images
<img width="753" height="519" alt="image" src="https://github.com/user-attachments/assets/117f4df0-a982-4e6a-9dc4-fcccebd93309" />
<img width="753" height="436" alt="image" src="https://github.com/user-attachments/assets/c72725c4-8d53-4548-874b-bf01887bced4" />

------

# date:17/12
# time spent:1hr
## description:
Finally I ran the design check in KiCad to find any mistakes
After fixing things it showed zero errors and zero missing connections
The schematic and the PCB matched perfectly
Then I opened the 3D view and saw the whole board for the first time
Seeing the capacitors, coils, connectors and chips in 3D made it feel real
Next step is to get it made and build it for real
## Images
<img width="640" height="566" alt="image" src="https://github.com/user-attachments/assets/0e413268-b410-48d4-91fe-c2316d7aba12" />
<img width="753" height="635" alt="image" src="https://github.com/user-attachments/assets/4068eeb1-8688-431e-a9ae-799e60fdbf10" />
<img width="753" height="409" alt="image" src="https://github.com/user-attachments/assets/8f69f800-1aea-45cf-93fb-9986d2b0c44e" />
