Plugins do not pass messages (data) to each other

All data is centrally stored using get_data / set_data functions (any data is storable / retrievable)
- specialized kinematic / dynamic functions are available for the robot's degrees of freedom (these are optional- the same functionality can be achieved through get_data / set_data) 

get_variable - allows you to retrieve read only data that is set in the XML file
- I can make as many arbitrary values and retrieve them from the XML file

