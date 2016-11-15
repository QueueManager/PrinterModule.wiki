![](https://github.com/QueueManager/LED_DisplayModule/raw/master/logos.png)


# **Students**
* [Caroline Lima](https://github.com/orgs/QueueManager/people/CarolFLima)
* [Isadora Cardoso](https://github.com/icps)
* [Karlson Tellicio Bezerra](https://github.com/orgs/QueueManager/people/ktellicio)
* [Thiago Miranda](https://github.com/orgs/QueueManager/people/ThiagoCM)

# **Teacher**
* [Rodrigo Peixoto](https://github.com/rodrigopex)
* ECOM059 2016.1 - _Micocontrollers and Applications_ class


## **Printer Module**

* Module Diagrams

![](https://github.com/QueueManager/PrinterModule/blob/master/diagrams/Diagram%20.png?raw=true)

![](https://github.com/QueueManager/PrinterModule/blob/master/diagrams/Printer%20Diagram%201.png)

**The microcontroller and the Thermal Printer will communicate using TTL(UART).**

## **Specifications**

* **Input Data**
1. The password code will be sent for the Printer Module by I2C from the User Module.

* **Output Data** [Will be done only if the rest of the project is finished.]
1. Alert message to the User Module, warning the end of the printing.
2. Light up a green or red LED, that's related to the printer status.
3. Messages alerts to the User Module about the printer status. (Ex: working fine, out of paper, etc)