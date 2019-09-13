### Motor

Currently the motor controller script works by setting the current to pass through the motor. Because of the way our FSESC is configured we pass this value through to the motor in the background multiple times per second. Here is the loop that is being repeated:

` 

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
`