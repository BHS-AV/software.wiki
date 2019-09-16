## Init
The initialization of a Motor object requires a serial connection to be passed as a parameter. The required baud rate is 11520

```python
import Motor

motor_Object = Motor(serial.Serial('COM3', 11520, timeout=0.1)
```

