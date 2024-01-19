Welcome to the UDP-Protocol-API wiki!
`Updated in Oct 11 2023`
- [Units & Definitions:](#units--Definitions)
- [**一、 Initialize Robot**](#一-initialize-robot)
  - [**1.Power ON/OFF**](#1power-onoff)
  - [**2. Listening mode**](#2-listening-mode)
  - [**3. Joint Calibration**](#3-joint-calibration)
- [**二、Joint controlling**](#二joint-controlling)
  - [**1.Get Joint status**](#1get-joints-status)
  - [**2. Single Joint move once**](#2-robotjoints-move-once)
  - [**3. Multi-Joint move**](#3-robotjoints-move-multi-time)
  - [**4. Cartesian control**](#4-cartesian-control)
- [**三、Dragging to Teach**](#三dragging-to-teach)
  - [**1. Enable/Dragging to Teach**](#1-enabledragging-to-teach)
  - [**2. Disable Dragging to teach**](#2-disable-dragging-to-teach)
  - [**3. Replaying**](#3-replaying)
  - [**4. Stop replaying（Disable replaying mode）**](#4-stop-replayingdisable-replaying-mode)
- [**四、I\/O Tools**](#四io-tools)
  - [**1. Gripper Control**](#1-gripper-control)

## Units & Definitions:
> **Speed**: Arc/Second;

> **Position**: Arc;

> **Time**: Second;

> **Current**: A;

> **Voltage**: V;

> **Joint ID**: rang 1~9. 1-7 means robotic arm joint, 8 means Gripper V1, 9 means Gripper V2.

> **Correspondence code**: This field used in request command is customized by developpe, and must be attached in reply message. 
    By this way we add the reponse feature for UDP communication to show whether there is udp packet loss. We suggest this code creased once per request to avoid to be conflict with the different request.     

> **Most of the command control axis 1~7, unless specified statement of including gripper control by Joint ID of 8(V1 model) or 9(V2 model).  

## **一、 Initialize Robot**
 ### **1.Power ON/OFF**

*When it's powered on, B1 is set to position control mode by default.

  **Request:：**
> - Length: 10 Bytes，Data is Little End。
> - 0~1 Bytes, Command Number（uint16\_t） is 10。
> - 2~3 Bytes, Data Length（uint16\_t），is 10。
> - 4~7 Bytes, Correspondence code(uint32\_t)，random number under 9 digits. This code in return data should be same as sent for data verfication。
> - 8~9 Bytes(uint16\_t）,0 means Power OFF，1 means Power ON。

<table>
  <tr>
   <td>Request bytes</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td>
  </tr>
  <tr>
   <td>Data field</td><td colspan="2">Command Number</td><td colspan="2"> Data Length</td><td colspan="4">Correspondence code</td><td colspan="2">POWER status<br>0:OFF/1:ON</td> 
 </tr>
  <tr>
   <td>Data</td><td colspan="2">10</td><td colspan="2">10</td><td colspan="4">Random number 9 digits</td><td colspan="2">0 | 1</td> 
 </tr>
  <tr>
   <td>Type</td><td colspan="2">uint16_t</td><td colspan="2">uint16_t</td><td colspan="4">uint32_t</td><td colspan="2">uint16_t</td>
  </tr>
</table>

> - By default, this command means to power on all joints including the end tool like V1 or V2 gripper. 

 **Return：**
> - Length: 9 Bytes
> - The 9th Byte means success or failure
> - 0：failure ， 1：success

<table>
  <tr>
   <td>Return bytes</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td>
  </tr>
  <tr>
   <td>Data</td><td colspan="2">Command Number, 10</td><td colspan="2">Length, 9</td><td colspan="4">Correspondence code</td><td colspan="1">0: Failure，1: Success</td> 
 </tr>
  <tr>
    <td>Type</td><td colspan="2">uint16_t</td><td colspan="2">uint16_t</td><td colspan="4">uint32_t</td><td>uint8_t</td>
  </tr>
  </tr>
</table>

 ### **2. Listening mode**

The command to check the listening mode status (Ready to work)

 **Request:：**
> - Length 8 Bytes，Data is Little End。
> - 0~1 Bytes: Command Number（uint16\_t）, 11。
> - 2~3 Bytes: Data length（uint16\_t），8。
> - 4~7 Bytes: Correspondence code(uint32\_t)，random number under 9 digits. This code in return data should be same as sent for data verfication。

<table>
  <tr>
   <td>Request bytes</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td>
  </tr>
  <tr>
   <td>Data</td><td colspan="2">Command Number, 11</td><td colspan="2">Length, 8</td><td colspan="4">Correspondence code</td> 
 </tr>
  <tr>
   <td>Type</td><td colspan="2">uint16_t</td><td colspan="2">uint16_t</td><td colspan="4">uint32_t</td>
  </tr>
</table>

 **Return：**
> - Length: 15 Bytes
> - The first 8 Bytes

<table>
  <tr>
   <td>First 8 Btyes</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td>
  </tr>
  <tr>
   <td>Data</td><td colspan="2">Command Number, 11</td><td colspan="2">Length, 15</td><td colspan="4">Correspondence code</td> 
 </tr>
  <tr>
   <td>Type</td><td colspan="2">uint16_t</td><td colspan="2">uint16_t</td><td colspan="4">uint32_t</td>
  </tr>
</table>

> - The last 7 Bytes：|1~7 means Joint status| ，if anyone is 0, that means the robot is not ready yet.
> - Joint ID returned is 1~9，type is uint8.
> - Joint ID of 8, represents Gripper V1, 9 means Gripper V2

<table>
  <tr>
   <td>Last 7 Btyes</td><td>8</td><td>9</td><td>10</td><td>11</td><td>12</td><td>13</td><td>14</td>
  </tr>
  <tr>
   <td>Data</td><td colspan="7">Joint 1~7 status</td> 
 </tr>
  <tr>
   <td>Type</td><td colspan="7">uint8_t</td>
  </tr>
</table>

 ### **3. Joint Calibration**

 **Request:：**

> - Length: 12 Bytes，Little End。
> - 0~1 Bytes: Command Number（uint16\_t） is 7。
> - 2~3 Bytes: Command Length(=（uint16\_t），is 12。
> - 4~7 Bytes: Correspondence code(uint32\_t)，random number under 9 digits. This code in return data should be same as sent for data verfication。
> - 8\~11 Bytes: （uint32\_t）the specific joint ID to calibrate（range: 1\~9）。

<table>
  <tr>
   <td>Request bytes</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td><td>10</td><td>11</td>
  </tr>
  <tr>
   <td>Data</td><td colspan="2">Command Number, 7</td><td colspan="2">Length, 12</td><td colspan="4">Correspondence code</td><td colspan="4">Joint ID to be calibrated<br>any of 1~9</td>
 </tr> 
  <tr>
   <td>Type</td><td colspan="2">uint16_t</td><td colspan="2">uint16_t</td><td colspan="4">uint32_t</td><td colspan="4">uint32_t</td>
  </tr>
</table>

> -Joint ID of 8, represents Gripper V1, 9 means Gripper V2

 **Return：**
> - Length: 9 Bytes。
> - the 9th Byte: the result of calibration. 0 means failed, 1 means success。

<table>
  <tr>
   <td>Return bytes</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td>
  </tr>
  <tr>
   <td>Data</td><td colspan="2">Command Number, 7</td><td colspan="2">Length, 9</td><td colspan="4">Correspondence code</td><td>0: Failure，1: Success</td> 
 </tr>
  <tr>
   <td>Type</td><td colspan="2">uint16_t</td><td colspan="2">uint16_t</td><td colspan="4">uint32_t</td><td>uint8_t</td>
  </tr>
</table>

## **二、Joint controlling**
 ### **1.Get Joints status**

 **Request:：**

> - Length is 8 Bytes，Data is Little End。
> - 0~1 Bytes, Command Number（uint16\_t） is 1。
> - 2~3 Bytes, Command Length（uint16\_t） is 8。
> - 4~7 Bytes, Correspondence code(uint32\_t)，attached by the end of Return Data。

<table>
  <tr>
   <td>Request bytes</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td>
  </tr>
  <tr>
   <td>Items</td><td colspan="2">Command Number</td><td colspan="2">Length</td><td colspan="4">Correspondence code</td> 
 </tr>
<tr>
   <td>Data</td><td colspan="2">  1</td><td colspan="2">8</td><td colspan="4">Random number</td> 
 </tr>
  <tr>
   <td>Type</td><td colspan="2">uint16_t</td><td colspan="2">uint16_t</td><td colspan="4">uint32_t</td>
  </tr>
</table>

**Return：**
> - Length is 124 Bytes。
> - The first 8 Bytes

<table>
  <tr>
   <td>First 8 bytes</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td>
  </tr>
  <tr>
   <td>Data</td><td colspan="2">Command Number, 1</td><td colspan="2">Length, 124</td><td colspan="4">Correspondence code</td>
 </tr>
  <tr>
    <td>Type</td><td colspan="2">uint16_t</td><td colspan="2">uint16_t</td><td colspan="4">uint32_t</td>
  </tr>
</table>

> - The last 116 Bytes are |Joint ID 1\~8 position|Joint ID 1\~8 speed| X-Y-Z |Roll-Pitch-Yaw angles|XYZ speed|R-P-Y angular speed|Arm Angle|
> - Data type of 116 bytes is float. Every specific status(position/speed/x/y/z/angles) of a joint has 4 bytes, uint_8 each byte.

<table>
  <tr>
   <td>Last 116 bytes</td><td>Joint 1~7 & Gripper position</td><td>Joint 1~7 & gripper speed</td><td>X-Y-Z position</td><td>R-P-Y angles</td><td>X-Y-Z speed</td><td>R-P-Y Anglular speed</td><td>Arm Angle</td>
  </tr>
  <tr>
   <td>Type</td><td colspan="7">float</td>
  </tr>
</table>

> - Joint movement is not for gripper control, so the data of the joint 8 is filled with 0.

 ### **2. Robot/Joints move once**

Attention: Even if moving a specific joint, the other joints target position is filled with the last position. 
> - ### **Request:：**
> - Length: 44 Bytes, Little End。
> - The first 8 Bytes: Command Number、Length 、Correpondence code。
> - Last 36 Bytes： |Joint ID 1~8 target postion|time to target(second)|

<table>
  <tr>
   <td>Request bytes</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8~43</td>
  </tr>
  <tr>
   <td>Data</td><td colspan="2">Command Number, 4</td><td colspan="2">Length, 44</td><td colspan="4">Correspondence code</td><td>Joint 1-8 target position | Time to target</td>
 </tr>
  <tr>
   <td>Type</td><td colspan="2">uint16_t</td><td colspan="2">uint16_t</td><td colspan="4">uint32_t</td><td colspan="4">float</td>
  </tr>
</table>

> - Joints movement is not for gripper control, so the data of the joint 8 is filled with 0.

 **Return：**

> - Length: 9 Bytes。
> - The 9th Byte return 0：failure, 1：success。

<table>
  <tr>
   <td>Return bytes</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td>
  </tr>
  <tr>
   <td>Data</td><td colspan="2">Command Number, 4</td><td colspan="2">Length, 9</td><td colspan="4">Correspondence code</td><td colspan="1">0: Failure，1: Success</td> 
 </tr>
  <tr>
   <td>Type</td><td colspan="2">uint16_t</td><td colspan="2">uint16_t</td><td colspan="4">uint32_t</td><td>uint8_t</td>
  </tr>
</table>

### **3. Robot/Joints move multi-time**

**Request Data**

> - Length, 12+36\*N Bytes（Less than 500K）。
> - The first 12 Bytes means,

<table>
  <tr>
   <td>First 12 bytes</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td><td>10</td><td>11</td>
  </tr>
  <tr>
   <td>Data</td><td colspan="2">Command Number, 5</td><td colspan="2">Length, 12+36*N</td><td colspan="4">Correspondence code</td><td colspan="4">N </td>
 </tr> 
  <tr>
   <td>Type</td><td colspan="2">uint16_t</td><td colspan="2">uint16_t</td><td colspan
</table>="4">uint32_t</td><td colspan="4">uint32_t</td>
  </tr>
</table>

> - Every 36 Bytes are |Joint 1~8 position| Time to target|, that is same as the last 36 byte in the "Single Joint move once" command.
    N means the total amount of target data list,that is the times of the target position you send.
> - Time to the target of each data list is the duration from the beginning( Not the interval between each adjacent command)。 That meeans the time value for consequent data should be increasing strictly. 
    E.g. if the interval is 1 second, the time for each command should be as below.
    1,2,3,4,5... not 1,1,1,1
> - If the data cann't be sent in once command, the time has to be recalculated from 0 for next request。

<table>
  <tr>
   <td>36 bytes of each joint's data</td><td> 12~35 </td> 
  </tr>
  <tr>
   <td>Data</td><td>Joint ID 1~8 target position  | Time to target</td>
 </tr> 
  <tr>
   <td>Type</td><td>float</td>
  </tr>
</table>

> - Joint movement command is not for gripper control, so the data of the joint 8(V1 model) or 9(V2 model) is filled with 0.

 **Return：**

> - Length is 9 Bytes。
> - The 9th Byte return 0：failure, 1：success。

<table>
  <tr>
   <td>Return bytes</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td>
  </tr>
  <tr>
   <td>Data</td><td colspan="2">Command Number, 5</td><td colspan="2">Length, 9</td><td colspan="4">Correspondence code</td><td>0: Failure，1: Success</td> 
 </tr>
  <tr>
   <td>Type</td><td colspan="2">uint16_t</td><td colspan="2">uint16_t</td><td colspan="4">uint32_t</td><td>uint8_t</td>
  </tr>
</table>

### **4. Cartesian control**

 **Request:：**
> - Length: 40 Bytes，Little End。

<table>
  <tr>
   <td>Return bytes</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8~39</td>
  </tr>
  <tr>
   <td>Data</td><td colspan="2">Command Number, 6</td><td colspan="2">Length, 40</td><td colspan="4">Correspondence code</td><td>|X-Y-Z|R-P-Y|arm angle|Time to target|</td> 
 </tr>
  <tr>
   <td>Type</td><td colspan="2">uint16_t</td><td colspan="2">uint16_t</td><td colspan="4">float</td><td>float</td>
  </tr>
</table>

 **Return：**

> > - Length is 9 bytes。
> > - The 9th Byte returns 0：failure, 1：success, 2：ik error。

<table>
  <tr>
   <td>Return bytes</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td>
  </tr>
  <tr>
   <td>Data</td><td colspan="2">Command Number, 6</td><td colspan="2">Length, 9</td><td colspan="4">Correspondence code</td><td>0: Failure，1: Success, 2: ik error</td> 
 </tr>
  <tr>
   <td>Type</td><td colspan="2">uint16_t</td><td colspan="2">uint16_t</td><td colspan="4">uint32_t</td><td>uint8_t</td>
  </tr>
</table>

## **三、Dragging to Teach**
### **1. Enable/Dragging to Teach**

**Request:：**

> - Length 8 Bytes，Data isLittle End。
> - 0~1 Bytes means Command Number（uint16\_t）, 1。
> - 2~3 Bytesis means Command Length（uint16\_t）, 8。
> - 4~7 Bytes means Correspondence code，attached by the end of Return Data。

<table>
  <tr>
   <td>Request bytes</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td>
  </tr>
  <tr>
   <td>Data</td><td colspan="2">Command Number, 2</td><td colspan="2">Length, 8</td><td colspan="4">Correspondence code</td> 
 </tr>
  <tr>
   <td>Type</td><td colspan="2">uint16_t</td><td colspan="2">uint16_t</td><td colspan="4">uint32_t</td>
  </tr>
</table>

 **Return：**
> - Length is 9 Bytes。
> - The 9th byte return 0：failure, 1：success, 2：It's Teaching 。

<table>
  <tr>
   <td>Return bytes</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td>
  </tr>
  <tr>
   <td>Data</td><td colspan="2">Command Number, 2</td><td colspan="2">Length, 9</td><td colspan="4">Correspondence code</td><td>result<br>0/1/2</td> 
 </tr>
  <tr>
   <td>Type</td><td colspan="2">uint16_t</td><td colspan="2">uint16_t</td><td colspan="4">uint32_t</td><td>uint8_t</td>
  </tr>
</table>


### **2. Disable Dragging to teach**

 **Request:：**

> - Length 8 Bytes，Data isLittle End。
> - 0~1 Bytes means Command Number（uint16\_t）, 3。
> - 2~3 Bytes means Command Length（uint16\_t），8。
> - 4~7 Bytes means Joint ID list (uint32\_t)，attached by the end of Return Data。

<table>
  <tr>
   <td>Request bytes</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td>
  </tr>
  <tr>
   <td>Data</td><td colspan="2">Command Number, 3</td><td colspan="2">Length, 8</td><td colspan="4">Correspondence code</td> 
 </tr>
  <tr>
   <td>Type</td><td colspan="2">uint16_t</td><td colspan="2">uint16_t</td><td colspan="4">uint32_t</td>
  </tr>
</table>


**Return：**
> - Length is 9 Bytes。
> - The 9 Bytes return 0：failure, 1：success.

<table>
  <tr>
   <td>Return bytes</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td>
  </tr>
  <tr>
   <td>Data</td><td colspan="2">Command Number, 3</td><td colspan="2">Length, 9</td><td colspan="4">Correspondence code</td><td>Result<br>0/1</td> 
 </tr>
  <tr>
   <td>Type</td><td colspan="2">uint16_t</td><td colspan="2">uint16_t</td><td colspan="4">uint32_t</td><td>uint8_t</td>
  </tr>
</table>

### **3. Replaying**

**Refer to: [**3. Multi-Joint move**](#3-multi-joint-move)


### **4. Stop replaying（Disable replaying mode）**

**Request:：**

> - Length: 8 Bytes，Little End。
> - 0~1 Bytes: Command Number（uint16\_t）, 8。
> - 2~3 Bytes: Command Length（uint16\_t）, 8。
> - 4~7 Bytes: Correspondence code，attached by the end of Return Data。

<table>
  <tr>
   <td>Request bytes</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td>
  </tr>
  <tr>
   <td>Data</td><td colspan="2">Command Number, 8</td><td colspan="2">Length, 8</td><td colspan="4">Correspondence code</td> 
 </tr>
  <tr>
   <td>Type</td><td colspan="2">uint16_t</td><td colspan="2">uint16_t</td><td colspan="4">uint32_t</td>
  </tr>
</table>

 **Return：**
> - Length: 9 Bytes
> - The 9 Bytes return 0：failure, 1：success.

<table>
  <tr>
   <td>Return bytes</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td>
  </tr>
  <tr>
   <td>Data</td><td colspan="2">Command Number, 8</td><td colspan="2">Length, 9</td><td colspan="4">Correspondence code</td><td>Result<br>0/1</td> 
 </tr>
  <tr>
   <td>Type</td><td colspan="2">uint16_t</td><td colspan="2">uint16_t</td><td colspan="4">uint32_t</td><td>uint8_t</td>
  </tr>
</table>

## **四、I\/O Tools**
Refer: [**Gripper Auto-Calibration**](#3-joint-calibration)
### **1. Gripper Control**

 **Request:：**
> - Length: 13 Bytes，Little End
> - 0~1 Bytes, Command Number（uint16\_t）, 9
> - 2~3 Bytes: Command Length（uint16\_t）， 8
> - 4~7 Bytes: Correspondence code， attached by the end of Return Data.
> - 8~9 Bytes（uint16\_t）,0 means to Release，1 means to Hold.
> - 10\~11 Bytes（uint16\_t）, the Intensity of holding(range: 1\~300)；default 10.
> - The 12th byte represents Gripper ID, value=0 means 0x18 (Gripper V1) ; Value=1 means 0x19(Gripper V2)

<table>
  <tr>
   <td>First 12 bytes</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td><td>10</td><td>11</td><td>12</td>
  </tr>
  <tr>
   <td>Data</td><td colspan="2">Command Number, 9</td><td colspan="2">Length, 13</td><td colspan="4">Correspondence code</td><td colspan="2">Action<br>0: Release|1: Hold</td><td colspan="2">Intensity</td><td colspan="1">0 | 1</td>
 </tr> 
  <tr>
   <td>Type</td><td colspan="2">uint16_t</td><td colspan="2">uint16_t</td><td colspan="4">uint32_t</td><td colspan="2">uint16_t</td><td colspan="2">uint16_t</td><td>uint8_t</td>
  </tr>
</table>


 **Return：**
> - Length: 9 Bytes
> - The 9th Bytes means the excution result
> - 0：failure, 1：success

<table>
  <tr>
   <td>Return bytes</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td>
  </tr>
  <tr>
   <td>Data</td><td colspan="2">Command Number, 9</td><td colspan="2">Length, 9</td><td colspan="4">Correspondence code</td><td>Result: 0/1</td> 
 </tr>
  <tr>
   <td>Type</td><td colspan="2">uint16_t</td><td colspan="2">uint16_t</td><td colspan="4">uint32_t</td><td colspan="2">uint8_t</td>
  </tr>
</table>

## Update log:
10/12/2023 
1, Revise the data format of  N  in the "Mult-joint moving" item. 
2, Clearify the exact meaning of Time to Target.  See the memo by the "Mult-joint moving" item.