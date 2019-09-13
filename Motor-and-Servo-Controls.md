### Motor

The goal of this library is simply to write a program that can control how much we want the wheel to spin. Or more technically we want to be able to control how much current is running through the motor while making it as safe and fail proof as possible.

***
To accomplish this we use serial communications to send signals to the FSESC that in turn safely applies current to the motor. Ordinarily this requires knowledge of serial protocol as well as byte shifts in order to send numbers bigger than 255 over a buffer. Luckily a preexisting library called `PyVesc` exist which allows us to easily encode the values to be sent. 

This allows our encoding method to look like this:
```python

@staticmethod
def current_packet(value) -> bytes:

    message = pyvesc.SetCurrent(value)
    packet = pyvesc.encode(message)
    return packet

```
Once the data is encoded into bytes we can send it across the cable using the `pySerial` library. Although this library has many advanced uses and different methods we don't need to use all of those features. The only features we really need is the ability to send values to the FSESC.

To use this library we had to initialize a port object with the line:
```python
port_Object = serial.Serial("COM3", 11520, timeout=0.1)
```
This creates initalizes the port at location `COM3` and sets the message speed or `baud rate` to 11520, the speed required by the FSESC, the final parameter `timeout=0.1` is vital for making sure your program does not wait forever for the port to connect. If the port isn't plugged in you want the program to shut down, not wait eternally for a new plug. 

***
Currently the motor controller script works by setting the current to pass through the motor. Because of the way our FSESC is configured we pass this value through to the motor in the background multiple times per second. Here is the loop that is being repeated:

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


Simply the loop writes the specified current to the FSESC for every moment in time that hasn't already passed.




