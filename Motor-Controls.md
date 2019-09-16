# Motor

The goal of this library is simply to write a program that can control how much we want the wheel to spin. Or more technically we want to be able to control how much current is running through the motor while making it as safe and fail proof as possible.

***

### PyVesc
To accomplish this we use serial communications to send signals to the FSESC that in turn safely applies current to the motor. Ordinarily this requires knowledge of serial protocol as well as byte shifts in order to send numbers bigger than 255 over a buffer. Luckily a preexisting library called `PyVesc` exist which allows us to easily encode the values to be sent. 

This allows our encoding method to look like this:
```python

@staticmethod
def current_packet(value) -> bytes:

    message = pyvesc.SetCurrent(value)
    packet = pyvesc.encode(message)
    return packet

```
### PySerial
Once the data is encoded into bytes we can send it across the cable using the `pySerial` library. Although this library has many advanced uses and different methods we don't need to use all of those features. The only features we really need is the ability to send values to the FSESC.

To use this library we had to initialize a port object with the line:
```python
port_Object = serial.Serial("COM3", 11520, timeout=0.1)
```
This initializes the port at location `COM3` and sets the message speed or `baud rate` to 11520, the speed required by the FSESC, the final parameter `timeout=0.1` is vital for making sure your program does not wait forever for the port to connect. If the port isn't plugged in you want the program to shut down, not wait eternally for a new plug. 

#### Write and Flush
The Serial Class comes with two methods that we need to use. The obvious method is the `write(BYTES)` method. This method sends bytes through the established connection, the only data type allowed to be sent is `Bytes`. The less obvious method is the `flush()` method. This method essentially prevents from any unwanted behavior by flushing the buffer every time it is called. Currently we haven't seen this have direct correlation to any issues, however it keeps only needed values in the buffer.

```python
port_Object.write(PyVesc_Packet)
port_Object.flush()
```

### Final Result
Using these two libraries we can write a program that will send a current of 3000 miliamps to the Motor with these lines

```python
import serial
import pyvesc

port_Object = serial.Serial('COM3', 11520, timeout = 0.1)

message = pyvesc.SetCurrent(3000)
packet = pyvesc.encode(message)

port_Object.write(packet)
port_Object.flush()

```

### Complications
If you were to run the code above you might notice that it either doesn't spin the wheel or it only spins for a couple seconds before fading out. As far as we can tell this is because the FSESC is setup in such a way that it immediately moves on to the next packet which in this case is nothing so the current is set to 3000 for one cycle before falling to 0. If you were to encase the serial write command to loop it would stay at 3000 until the loop exit condition is met.

### Encapsulation
Although the included libraries allow us to simplify writing the motor, we want to simplify it even further. Not just so we can write more pythonic code but also so we can ensure the values passed are safe. To do this we created a class file with individual methods and variables for controlling the motor.

**_At this point if you are not familiar with Object-Oriented Programming concepts you should stop and read [this](https://www.tutorialspoint.com/python/python_classes_objects.htm) and make sure you understand it_**

***

## The Motor Class:
We built our class with safety and expandability in mind. We want to make sure that if something goes wrong that the motor stops in a safe and predefined way, at no point do we want the motor to act outside of our control. 

***
Currently the motor controller script works by setting the current to pass through the motor. Because of the way our FSESC is configured we pass this value through to the motor in the background multiple times per second. Here is the loop that is being repeated:
```python
@threaded
def run(self):
    while self.active:

        self.current_time = time.time()
        if self.current_time != self.previous_time:
            print("Current: ", self.current)
            try:
                self.FSESC.write(self.current_packet(self.current))
                self.FSESC.flush()
            except:
                raise Exception("COULD NOT WRITE TO FSESC")
            self.previous_time = time.time()
```

Simply the loop writes the specified current to the FSESC for every moment in time that hasn't already passed.

