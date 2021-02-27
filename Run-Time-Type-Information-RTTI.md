# Run Time Type Information [RTTI]

[Checkout code here](https://github.com/JoanaMota/LearnCPP/blob/main/VirtualFunctions/8_run_time_type_information.cpp)

**RTTI** is the mechanism that exposes information about an Object data type during runtime. This feature can be available only when the class has at least one virtual function so it allows that type of an object to be determined when the object or program is executing.

There are 3 elements to use RTTI:
- `dynamic_cats` is used for the conversion of polymorphic types.
- `typeid` is used to identify the exact type of an object
- `type_info` is used to hold the type information return by the `typeid` operator.


Dynamic cast only works if it acts on a polymorphic class type so the Base class must have at least one virtual function.
