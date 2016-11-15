![](https://github.com/QueueManager/LED_DisplayModule/raw/master/logos.png)


# **Students**
* [Caroline Lima](https://github.com/orgs/QueueManager/people/CarolFLima)
* [Isadora Cardoso](https://github.com/icps)
* [Karlson Tellicio Bezerra](https://github.com/orgs/QueueManager/people/ktellicio)
* [Thiago Miranda](https://github.com/orgs/QueueManager/people/ThiagoCM)

# **Teacher**
* [Rodrigo Peixoto](https://github.com/rodrigopex)
* ECOM059 2016.1 - _Microcontrollers and Applications_ class


## **Diagrams**

![](https://github.com/QueueManager/PrinterModule/blob/master/diagrams/Diagram%20.png?raw=true)

![](https://github.com/QueueManager/PrinterModule/blob/master/diagrams/Printer%20Diagram%201.png)

## **Communication**

* The Printer Module(Slave) will communicate with the User Module(Master) by I2C. The password will be sent for the Printer Module this way and will be printed. The Printer Module will send information about the printer status back to the User Module by I2c, but this will only be done if the module is working fine.

* TTL UART communication will be used to send data from the microcontroller to the thermal printer.

## **Specifications**

* **Input Data**
1. The password code, sent by User Module.

* **Output Data** [Will be done only if the rest of the project is finished.]
1. Alert message to the User Module, warning the end of the printing.
2. Light up a green or red LED, that's related to the printer status.
3. Messages alerts to the User Module about the printer status. (Ex: working fine, out of paper, etc)

* **Materials**
* PIC 16F883
* Thermal Printer CSN A2
* Coil 57-58mm
* Structure for the whole module

## **Conclusion** [So far]
* I2C communication is not working. It's working fine on the simulation process(by using Proteus software). While using two PICs(16F883), there's no response from the Slave.
* We've set the Thermal Printer to work with an Arduino first, using TTL UART, and worked fine. Using the PIC16F883, there's only trash being printed. The most reasonable reason is because there's something wrong with the frequency that the commands are sent.