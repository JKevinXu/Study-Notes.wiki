### What is step function

Recently I used step function to divide the system into different components, which can be distributed. By distributed, it means

* The components can be executed in different packages
* The execution of each component can be picked up by different machines
In the AWS console, the components are defined as "activities", and they are controlled by a state machine.

### How is the worker gets