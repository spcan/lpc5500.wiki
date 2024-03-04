# Analog to Digital Converter (ADC)

## Driver structure

### ADC peripheral
 - Initializes the peripheral
 - Contains all the channels of the device
 - Enables the registering of commands
 - Contains the global configuration of the ADC

### ADC channel
 - Represents a physical measurement channel in the ADC complex
 - Can create (configurable) commands for itself

### ADC command
 - Represents a triggerable ADC command to perform a measurement
 - Must be registered in the ADC complex (through the ADC instance)
 - Can link to other commands
