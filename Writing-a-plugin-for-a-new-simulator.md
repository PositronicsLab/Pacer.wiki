There are 2 libraries compiled in the 'Locomotion' project:

The Plugin library contains just enough information to pass information between the controller and the simulator

    libLinksPlugin.so

The Controller library does not communicate with the simulator, it has its own internal model of the robot which it sets the state of using parameters of the `controller(.)` function:

        libLinks.so
