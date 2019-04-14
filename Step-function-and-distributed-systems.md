### What is step function

Recently I used step function to divide the system into different components, which can be distributed. By distributed, it means

* The components can be executed in different packages
* The execution of each component can be picked up by different machines
In the AWS console, the components are defined as "activities", and they are controlled by a state machine.

### Why we need step function

Using step function means we are adding extra complexities into the functionality. Although it provides the controller in the central State Machine system, there is extra overhead and computation cost in it. For the usage case of step function, the process itself is taking some time. Some steps are asynchronous and we may need to add waiting time between these steps. The waiting time is controlled and set by the state machine itself. In this case, it is a save of the thread in the worker machine itself.

### Any problem I faced