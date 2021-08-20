Welcome to the NITM wiki! Based on the Dual Heat Flux principle developed by Kei-Ichiro Kitamura in 2009 in the document [Development of a new method for the noninvasive measurement of deep body temperature without a heater.](https://pubmed.ncbi.nlm.nih.gov/19906554/) and with the help of the [**PCB manufacturer JLCPCB**](https://jlcpcb.com/RAT), I have developed a prototipe with the aim of measuring temperature of a non-accesible heat source as a final career project in the University of Oviedo, in Asturias.

![Overview](https://user-images.githubusercontent.com/12902013/130061493-3ef320ab-6244-4fb6-881e-47b5d25309dc.jpg)
![Overview](https://user-images.githubusercontent.com/12902013/130061498-493051b5-5949-4257-b5a7-b39802529abc.jpg)

![Front view](https://user-images.githubusercontent.com/12902013/130061504-030978e5-3b35-4c7c-8c74-bcd809d5c467.jpg)
The prototipe will be based on the microcontroller PIC16LF1825, which will communicate with the heat sensors ADT7422 via I2C, and will calculate the desired internal temperature after taking into account the heat insulation between each of the pair of sensors. Afterwards, the value will be displayed on the OLED display for the operator to acknowledge. The system will be connected to a 3,6V battery and will have two power buses, of 3,6V and 3V respectively. For achieving the 3V bus (needed for the sensors to work at their best accuracy) a DC-DC converter TPS62080ADSGT will be employed.
![](https://user-images.githubusercontent.com/12902013/130061567-a7533ecd-0dd9-4139-8846-66f06f26d89c.jpg)
Thanks to [**JLCPCB**](https://jlcpcb.com/RAT) I have been able to choose the smallest components for obtaining a portable and compact device, without compromising soldering viability and offering a very profesional final appearance.
![PCBs size comparison](https://user-images.githubusercontent.com/12902013/130061528-2b2b7561-2c4a-48a9-b207-c05e414e9ff1.jpg)
For the case of heat sensors, a very thin PCB was needed. **JLCPCB** has also helped a lot in this objective, providing a 0,6mm thin PCB which dissipated a very smaller amount of heat than the traditional ones.
![Heat sensors](https://user-images.githubusercontent.com/12902013/130061585-dc48fa5c-6318-43bd-b0bd-da8322ba57da.jpg)
![Heat sensors 2-by-2 disposition](https://user-images.githubusercontent.com/12902013/130061587-83acf7f5-7559-4b94-95b0-264e444a937a.jpg)