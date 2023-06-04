 ## 3D Model
|Name|Image|
|----|----|
|Body|![q1](https://github.com/M-division-2022-2023-Even/Repo-10/assets/130487390/fd9db07c-650e-4b46-bd3a-01d9d833e711)|
|Front Panel|![Q2](https://github.com/M-division-2022-2023-Even/Repo-10/assets/130487390/eda7f282-2a4e-46f0-9bcc-cbd4c9eab2f4)|
|Panel|![Q3](https://github.com/M-division-2022-2023-Even/Repo-10/assets/130487390/b8c67553-b90f-4112-b520-1941d2a5f0b1)|
|Base|![Q4](https://github.com/M-division-2022-2023-Even/Repo-10/assets/130487390/86ee973a-e35d-459c-ac7d-cabbdba84b4d)|
|Screw|![image](https://github.com/M-division-2022-2023-Even/Repo-10/assets/130487390/3e61529e-18b7-4ed3-91c5-48beda3cec8c)|
|Nut|![image](https://github.com/M-division-2022-2023-Even/Repo-10/assets/130487390/1c1b4f81-0035-44af-9b26-a5e0ebfea880)|
|Fan|![q5](https://github.com/M-division-2022-2023-Even/Repo-10/assets/130487390/5b6a32d2-aa6d-4cfa-80ee-43433d615344)|




## Flow Chart
![flow chart fan](https://github.com/M-division-2022-2023-Even/Repo-10/assets/130487390/e113d62f-7983-44d3-a4d6-b3c5ca8f50f6)

## Circuit Connection
![image](https://github.com/M-division-2022-2023-Even/Repo-10/assets/130487390/e753efc6-7c71-4e94-8bad-16fb88a57754)

## Bill of Materials
| SI.No | Part Name | Name Of The Consumable | Specification | Qty |



## Motor sizing and Battery sizing
### Dc motor selection
Wings=4

A1=area of arc

R=6.5cm  theta=30

A1=(theta/360)*pi*r*r=(30/360)*3.14*6.5*6.5

A1=11.06102 cm^2

A2=area of big circle -area of small circle

R1=1.5/2cm  R2=0.5/2cm

A2=3.14*0.75*0.75-3.14*0.25*0.25

A2=1.5707 cm^2

Total area(A)=4*A1+A2

A=4*11.06102+1.5707

**A=45.81478 cm^2**

Volume(V)=A*H

H=0.1cm

V=45.81478*0.1

**V=4.581478 cm^3**

Mass=V*Density

Density of steel =7.82g/cm^3

Mass=4.581478*7.85

**Mass=35.9646 g**

Force=m*g

Force=35.9646 *9.81=352.8127*10^(-3) N

**F=0.3528 N**

Torque=F*D

D=3 cm

Torque=0.3528 *3

**Torque=1.0584 N-cm**

Max torque=Torque*1.5

**Max torque=1.5876 N-cm**

**Since Max Torque =1.58 the rpm of the dc motor should be 150 rpm.**

### Battery sizing
300 mA*1.2 @12V=360 mA @12V

**Battery used:12V and 1A**







