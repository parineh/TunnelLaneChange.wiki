# Emergency Lane Violation Detection System in Tunnel
![image](https://github.com/parineh/TunnelLaneChange/assets/88362316/2fa0056e-ed69-480c-aa29-bad0ebeb86cf)

## Technical Specifications of the System:

##  1. System Overview:
The "Emergency Lane Violation Detection System" implemented in the Niayesh Tunnel is a sophisticated monitoring solution designed to ensure the integrity of emergency lanes. This system comprises three high-definition cameras strategically positioned throughout the tunnel, a central processing computer, and advanced communication equipment to facilitate real-time data transmission and analysis.



### 1.1 Cameras:
The cameras capture live video streams at a frame rate of 10 frames per second (fps), with the capability to adjust up to 75 fps or reduce as needed for optimal performance. These cameras monitor designated pathways, and the captured footage is transmitted via network cables to installed switches. Subsequently, the data is conveyed to the tunnel's traffic control room and the central computer of Mahya Company through optical fiber connections, ensuring high-speed and reliable data transfer.

![image](https://github.com/parineh/TunnelLaneChange/assets/88362316/459e226b-7383-48d3-bd2f-556d8666d31b)

![image](https://github.com/parineh/TunnelLaneChange/assets/88362316/aa713cbc-3a89-4975-8e46-715ea6e091e7)

### 1.2 Computer:
The video streams sent to the tunnel’s control room are processed by an industrial-grade computer equipped with Mahya ITS's "Emergency Lane Monitoring Software." This software employs advanced license plate recognition (LPR) technology rather than motion detection algorithms. It continuously monitors the emergency lane and, upon detecting a vehicle encroachment into predefined zones within the graphical interface, captures the vehicle's image and extracts the license plate number. This ensures precise identification and documentation of violations.

## 2. System Hardware:
The hardware infrastructure of the system is composed of several key components, including cameras, lenses, a central computer, and communication devices:

### 2.1 Cameras:
The cameras utilized are of the acA780-75gm model, renowned for their high resolution and reliability. Detailed specifications of these cameras are provided separately to ensure comprehensive understanding.

![image](https://github.com/parineh/TunnelLaneChange/assets/88362316/a538f504-c11d-4122-84fb-d2df4766d576)

![image](https://github.com/parineh/TunnelLaneChange/assets/88362316/e61b93a5-81e5-42fa-9782-99616bfd9f84)
![image](https://github.com/parineh/TunnelLaneChange/assets/88362316/2c817ca0-9073-4203-9d3c-52ddafa5760f)


### 2.2 Lenses:
The system employs Varifocal lenses with a variable focal length ranging from 12mm to 36mm, manufactured by Azure, a leading company specializing in megapixel lens production. These lenses offer superior image clarity and adaptability to various monitoring scenarios.

![image](https://github.com/parineh/TunnelLaneChange/assets/88362316/81318d7b-3ed9-4916-8638-59eda722bf66)


### 2.3 Housing:
The camera housings are equipped with infrared (IR) projectors, which supply the necessary invisible light for the IR cameras to effectively capture vehicle license plates even in low-light conditions.

![image](https://github.com/parineh/TunnelLaneChange/assets/88362316/96ddf24b-8c75-4ea4-a9ac-3a0ca2e6f3cd)


### 2.4 Computer:
The central processing unit is an industrial computer featuring a multi-core Intel Core i5 processor, 4GB of RAM, and appropriate graphics and network interface cards. This robust configuration ensures efficient image processing. After processing, the extracted data and images are transmitted to the relevant authorities for further action.

### 2.5 Communication Equipment:
To ensure seamless connectivity, CAT6 network cables are employed to link the cameras to the switches. From the switches to the tunnel control center, optical fiber cables are used to guarantee high-speed data transfer. Finally, from the control center switch to the central computer, appropriate CAT6 network cables are utilized to maintain consistent and reliable communication.

## 3. Software Features:
The system incorporates sophisticated license plate recognition software, developed by local experts. This software continuously monitors the video feeds from the cameras, immediately detects any violations, extracts the license plate numbers, annotates them on the corresponding images, and securely stores each image. The system then transmits these annotated images to the relevant authorities, ensuring timely and accurate reporting of infractions.

## 4. Software Configuration:
The preparation and configuration of the software for emergency lane control involve several critical steps:

    Integrating the cameras with the software.
    Defining necessary parameters for the cameras, such as frame rate settings.
    Graphically delineating the emergency lane areas within the software interface.
    Configuring additional parameters such as image storage locations, image retention periods, and other relevant settings.

## 5. Sample Images of Violating Vehicles:
Sample images of vehicles that have violated the emergency lane rules will be provided to illustrate the system’s capability in capturing and documenting such incidents effectively.

![image](https://github.com/parineh/TunnelLaneChange/assets/88362316/017b288f-2ba1-4341-84bb-c4a511668193)

![image](https://github.com/parineh/TunnelLaneChange/assets/88362316/da04b81b-f1ec-431a-97a0-2d4d6eb6c08f)

![image](https://github.com/parineh/TunnelLaneChange/assets/88362316/c99e0fa1-d400-453d-ba9d-9ea0bb8f3a7a)

![image](https://github.com/parineh/TunnelLaneChange/assets/88362316/0262d321-b039-4c8f-a17b-84687c786456)

![image](https://github.com/parineh/TunnelLaneChange/assets/88362316/5d62a4dc-1be7-495b-b86d-0f1d19c5d492)

![image](https://github.com/parineh/TunnelLaneChange/assets/88362316/433949a9-f81e-4ce4-880a-ed5a1dc271d2)


This comprehensive and technologically advanced system ensures the strict enforcement of emergency lane regulations, thereby enhancing overall tunnel safety and compliance.
