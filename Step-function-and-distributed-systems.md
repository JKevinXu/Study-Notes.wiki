### What is step function

Recently I used step function to divide the system into different components, which can be distributed. By distributed, it means

* The components can be executed in different packages
* The execution of each component can be picked up by different machines
In the AWS console, the components are defined as "activities", and they are controlled by a state machine.

### Why we need step function

Using step function means we are adding extra complexities into the functionality. Although it provides the controller in the central State Machine system, there is extra overhead and computation cost in it. For the usage case of step function, the process itself is taking some time. Some steps are asynchronous and we may need to add waiting time between these steps. The waiting time is controlled and set by the state machine itself. In this case, it is a save of the thread in the worker machine itself.

### Any problem I faced
One problem is testing. For our environment, there are test and prod hosts. And there are different stages in both test and prod host. There can be a case when the change is deployed into alpha stage, and not in beta yet. In this case, the testing running in alpha stage can fail if the code execution is picked by beta which has the old code. There are two ways of dealing with this: (1) configure the worker only to the host stage with the new code change, or (2) Configure the test suite in the latest test stage.

