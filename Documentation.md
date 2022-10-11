# Initialization
```c
bool bno055_init(bno055_t* imu)
```
## Usage:
To use the function, you need to initialize the I2C you want to use and also crate an instance of the `bno055_t` structure where you 
provide a pointer to the used I2C.
```c
I2C_HandleTypeDef hi2c1;
error_bno err;

void main(void) {
    bno = (bno055_t){
        .i2c = &hi2c1, .addr = BNO_ADDR, .mode = BNO_MODE_IMU,
    };
    if ((err = bno_init(&bno)) != BNO_OK) {
        printf("[x] Error initializing BNO\n");
        Error_Handler();
    }
    // If the init was successful, you can start using the sensor with all the other provided functions
    
    while (true) {
        ...
    }
}
```