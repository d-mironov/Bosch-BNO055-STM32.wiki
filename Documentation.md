# Initialization
```c
bool bno055_init(bno055_t* imu)
```
## Usage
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

# Unit Selection
```c
error_bno bno055_set_unit(bno055_t* bno, const bno055_temp_unitsel_t t_unit,
                          const bno055_gyr_unitsel_t g_unit,
                          const bno055_acc_unitsel_t a_unit,
                          const bno055_eul_unitsel_t e_unit);
```
With this you can select the unit for each sensor there are different units for.

## Possible Units

**Temperature Sensor Units**
```c
typedef enum bno055_temp_unitsel {
    BNO_TEMP_UNIT_C,
    BNO_TEMP_UNIT_F,
} bno055_temp_unitsel_t;
```
Temperature in:
- °C -> `BNO_TEMP_UNIT_C`
- °F -> `BNO_TEMP_UNIT_F`

**Gyroscope Sensor Units**
```c
typedef enum bno055_gyr_unitsel {
    BNO_GYR_UNIT_DPS,
    BNO_GYR_UNIT_RPS,
} bno055_gyr_unitsel_t;
```
Gyroscope data in:
- deg/s -> `BNO_GYR_UNIT_DPS`
- rev/s -> `BNO_GYR_UNIT_RPS`

**Accelerometer Sensor Units**
```c
typedef enum bno055_acc_unitsel {
    BNO_ACC_UNIT_M_S2,
    BNO_ACC_UNIT_MG,
} bno055_acc_unitsel_t;
```
Accelerometer data in:
- m/s^2 -> `BNO_ACC_UNIT_M_S2`
- mg -> `BNO_ACC_UNIT_MG`

**Euler Angles Units**
```c
typedef enum bno055_eul_unitsel {
    BNO_EUL_UNIT_DEG,
    BNO_EUL_UNIT_RAD,
} bno055_eul_unitsel_t;
```
Euler angles in:
- deg -> `BNO_EUL_UNIT_DEG`
- rad -> `BNO_EUL_UNIT_RAD`

## Usage
```c
```c
I2C_HandleTypeDef hi2c1;
error_bno err;

void main(void) {
    bno = (bno055_t){
        .i2c = &hi2c1, .addr = BNO_ADDR, .mode = BNO_MODE_IMU,
    };
    if ((err = bno_init(&bno)) != BNO_OK) {
        ...
    }

    err = bno055_set_unit(&bno, BNO_TEMP_UNIT_C, BNO_GYR_UNIT_DPS,
                          BNO_ACC_UNIT_M_S2, BNO_EUL_UNIT_DEG);
    if (err != BNO_OK) {
        printf("[BNO] Failed to set units. Err: %d\r\n", err);
    } else {
        printf("[BNO] Unit selection success\r\n");
    }
    // Now the desired units are set.

    
    while (true) {
        ...
    }
}
```