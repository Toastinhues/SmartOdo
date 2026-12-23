# SmartOdo The ultimate Odometer or bicycle Gear

### **What This project is**

SmartOdo is a solution for an issue many mountain bikers can face whether it is losing power on a rail or losing internet access the access to your GPS and trail details should never go with it, so I designed an overly complicated yet smart solution to that the SmartOdo

### **What It does-**

SmartOdo is an open-source project meant for almost any bike to turn into a smart bike with multitudes of features even commercials can't compete with. The main reason for the making of this project was because I genuinely love mountain biking but at trails where getting wifi on your phone or any sort of internet not having gps info or other vital information can be literally dangerous, and I plan to fix it with SmartOdo as its completely offline and sends accurate GPS info from a nearby satellite. ( very reliable as compared to a phone in my opinion

###  Why it exists 

Okay I mean I think you might Have already understood the jist of it and if not Let me give give you a summay

- It allows you to access vital info off the grid
- It has a almost 24hrs of battery life o a single charge allowing it to outlast almost all phones on a single charge mainly because of its huge 2s battery pact
- Its detachable from the bike so you dont have to worry about it being stolen
- It has features almost no one has

_HOPE YOU UNDERSTAND IT NOW <3_

#### Rendors of THE SmartOdo 

<img width="1220" height="627" alt="image" src="https://github.com/user-attachments/assets/43259c2a-e7f1-425c-9cec-e6352086de8a" />
<img width="1377" height="676" alt="image" src="https://github.com/user-attachments/assets/d13c973f-eb37-40e2-b759-b406d092c54e" />
<img width="1031" height="572" alt="image" src="https://github.com/user-attachments/assets/e662b9c3-ff44-4af9-9edc-965ec3ca0b39" />

#### PLanned features ( very Important ) 

- Full GPS system
- A speedometer
- Tells you when to change gears by checking the incline lvl
- it can show you what gear combination you currently have 
- Tell the time
- A horn 
- most importantly show a small map with eta's
- have a battery of around 2000 mah so it can last for 1 full day of use on one charge

#### PCB design and explanation 

**Body PCB (carrier board for CM4)** 

<img width="1026" height="802" alt="image" src="https://github.com/user-attachments/assets/0c48381d-2d75-4b0e-9f23-62fe0512d959" />

This tny PCB contains the Cm4 which allows it to do all teh calculations of ETA and manage the GPS with almost no lag making a seamless expierience and allowing for other parts to work together such as a GPS module along with a barometer for the gear suggestion feature there is a type c port for all the communications done through RS485 and the power for the display and esp32 which is built in!

**Head PCB (display board allowing the body and head to work together)**

<img width="777" height="791" alt="image" src="https://github.com/user-attachments/assets/06ff6d43-847a-4d60-b8d5-9931a7ecc607" />

This 1.75inch Pcb allows The main brain the CM4 or compute module 4 to communicate with the display and rendors all the features plus with the sleek design and just one cable its gonna be easy to manage and hard to brake making it perfect for mountain biking!

##### _The Schematics For the same_

<img width="871" height="712" alt="image" src="https://github.com/user-attachments/assets/b7c7065d-03e5-4ab5-8a3e-8dede4c0c1ca" />

## MORE INFO TO GET INTO IF YOU WANT TO BUILD

[Build Instructions](https://github.com/Toastinhues/SmartOdo/blob/main/Build%20Instructions.md)

[3D models/Files](https://github.com/Toastinhues/SmartOdo/blob/main/3D_Models)

## BOM




