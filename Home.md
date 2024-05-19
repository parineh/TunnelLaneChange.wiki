Welcome to the TunnelLaneChange wiki!

System Specifications

1-2 System Functionality Overview

The "Emergency Lane Violation Detection" system in the Niayesh Tunnel comprises three cameras installed at various locations within the tunnel, a central computer, and communication equipment.


1-1-2 Cameras
The cameras capture live images at a frame rate of 10 fps (adjustable up to 75 fps). These images are transmitted via network cables to installed switches and then to the tunnel traffic control room and M-ITS central computer via optical fiber.

Side view of the camera installed on the tunnel wall; the image shows the path of the network and power cables.

Front view of the camera installed on the tunnel wall; the camera captures violations from the rear.


2-1-2 Computer
Images transmitted to the tunnel control room are processed by an industrial computer running Mahya ITS's "Emergency Lane Control" software. This software is license plate-based (not motion-based) and continuously monitors the emergency lane. If a vehicle crosses into defined areas, the software captures an image of the violating vehicle and extracts the license plate number.


2-2 System Hardware
The system hardware includes three components: cameras, lenses, a computer, and communication equipment.


1-2-2 Cameras
The cameras used are acA780-75gm models with the following specifications:

    Resolution (horizontal/vertical): 782 pixels x 582 pixels
    Pixel Size (horizontal/vertical): 8.3 µm x 8.3 µm
    Frame Rate: 75 fps
    Mono/Color: Mono
    Interface: Gigabit Ethernet
    Video Output Format: Mono 8, Mono 12, Mono 12 Packed, YUV 4:2:2 Packed, YUV 4:2:2 (YUYV) Packed
    Pixel Bit Depth: 12 bits
    Synchronization: External trigger, free-run, Ethernet connection
    Exposure Control: Programmable via the camera API, external trigger signal
    Housing Size (L x W x H): 42 x 29 x 29 mm
    Housing Temperature: 0 °C - 50 °C
    Lens Mount: C-mount, CS-mount
    Digital Input: 1
    Digital Output: 1
    Power Requirements: PoE or 12 VDC
    Power Consumption (typical): 3.3 W
    Power Consumption PoE: 3.6 W
    Weight (typical): 90 g
    Conformity: CE, RoHS, GenICam, IP30, UL, FCC, PoE 802.3 af
    Sensor Vendor: Sony
    Sensor Name: ICX415
    Sensor Technology: Progressive Scan CCD, global shutter
    Sensor Size (optical): 1/2 inch
    Sensor Type: CCD
    Sensor Size: 6.49 mm x 4.83 mm

2-2-2 Lens
The lens used is a Varifocal type (variable focal length 12-36 mm) manufactured by Azure, a specialist in megapixel lenses.

3-2-2 Housing
The housing includes an IR projector that provides the necessary invisible light for the IR camera to detect license plates.


4-2-2 Computer
The computer used is an industrial type with a multi-core Core i5 CPU, 4GB RAM, and suitable graphics and network cards. All image processing operations are performed on this computer, and after processing, the extracted information and images are sent to the relevant centers.


5-2-2 Communication Equipment
To establish communication between the camera and the switch, CAT6 network cables are used, with fiber optics connecting the switch to the tunnel control center, and appropriate CAT6 network cables connecting the control center switch to the computer.
Software Features

The current system uses license plate recognition software developed by local experts, which continuously monitors the images received from the cameras, immediately detecting violations. The software extracts the license plate number, records it on the image, saves each image, and sends it to the relevant centers.

1-3 Preparation
The steps to prepare the software for emergency lane control are as follows:

    Introduce the cameras to the software.
    Define the necessary parameters for the cameras (such as fps).
    Define emergency lane areas graphically.
    Define additional settings such as image storage location, image dumping period, and more.


Sample Images:
![L100_M_79Y319_77_1_0_92_04_30_18_04_04_140](https://github.com/parineh/TunnelLaneChange/assets/88362316/24170df8-d0ab-4d4b-bfc3-92047b60b3ae)
![L100_M_76J697_79_1_2_92_04_30_14_31_53_250](https://
![L100_M_68N169_44_1_2_92_04_30_18_03_09_828](https://github.com/parineh/TunnelLaneChange/assets/88362316/73e9a158-02b4-4e9f-8c96-d67f7ca01ade)
github.com/parineh/TunnelLaneChange/assets/88362316/9a80fc33-71e5-49e4-9d55-5c67d6b9eeea)
