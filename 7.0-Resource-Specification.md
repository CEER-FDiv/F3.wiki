### 7.1 Mass Calculations: 

Mass formula for the following items is M= π*h.(r^2-(r-t)^2).mD
|Term Definition|
|-|
|h=Height of the cylinder|
|r=Outer radius|
|t=Thickness|
|mD=Mass Density|

|Sl no.| Item | Mass Calculated|
|-|-|-|
|1 | Vertical Pipe | 170.02gms |
|2 | Horizontal Pipe | 136.018gms |
|3 | Hopper | 212.16gms |

Total Mass = 545.19gms

### 7.1.2 Force Calculation

M = 0.51kg
F = μmg/g

F = 0.51*0.3
F = 0.153kgm/s^2

### 7.1.3 Torque Calculation

T = F*FOS   (FOS: Factor of safety)

T = 0.153*1.5
T = 0.223

On converting to kg-cm

T = 0.243/0.98
T = 2.21 kg-cm

### 7.1.4 Selection of Motor
As per the Standard Motor Selection chart, based on our torque = 2.21. We select a DC motor of speed 150 rpm.

### 7.2 ADAPTER SELETION
#### 7.2.1 Adapter selection for DC motor

|12v|Qty|Current|Total current|
|-|-|-|-|
|60rpm|1|300*1 mA|300 mA|
|200rpm|2|300*2 mA|600 mA|

##### By Multiplying FOS
   Total Current
                   =900 mA*1.1.5
                   =1.35 A
  Therefore we require 12v,1a Adaptor.

#### 7.2.2 For Arduino

|9v|Qty|Current|Total Current|
|-|-|-|-|
|Arduino mega 2560|1|20|20 mA|

##### By Multiplying FOS
   Total current 
                  =20 mA*1.5
                  =0.03 A
  Therefore we require 9v,1a Adaptor.




