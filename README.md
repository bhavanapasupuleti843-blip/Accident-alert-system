# Accident-alert-system
it states about accident alrets

#include "main.h"
#include <math.h>
#include <stdint.h>

I2C_HandleTypeDef hi2c1;

#define MPU6050_ADDR       (0x68 << 1)
#define MPU6050_PWR_MGMT   0x6B
#define MPU6050_ACCEL_XOUT 0x3B

#define IMPACT_THRESHOLD   2.5f
#define ALERT_DELAY_MS     500

int16_t accel_x, accel_y, accel_z;
float acceleration;
uint8_t alert_triggered = 0;

void MPU6050_Init(void)
{
    uint8_t data = 0x00;

    HAL_I2C_Mem_Write(
        &hi2c1,
        MPU6050_ADDR,
        MPU6050_PWR_MGMT,
        I2C_MEMADD_SIZE_8BIT,
        &data,
        1,
        100
    );
}

void MPU6050_Read(void)
{
    uint8_t buffer[6];

    HAL_I2C_Mem_Read(
        &hi2c1,
        MPU6050_ADDR,
        MPU6050_ACCEL_XOUT,
        I2C_MEMADD_SIZE_8BIT,
        buffer,
        6,
        100
    );

    accel_x = (int16_t)(buffer[0] << 8 | buffer[1]);
    accel_y = (int16_t)(buffer[2] << 8 | buffer[3]);
    accel_z = (int16_t)(buffer[4] << 8 | buffer[5]);
}

float Calculate_Acceleration(void)
{
    float x = accel_x / 16384.0f;
    float y = accel_y / 16384.0f;
    float z = accel_z / 16384.0f;

    return sqrtf(x*x + y*y + z*z);
}

void Accident_Detection(void)
{
    MPU6050_Read();

    acceleration = Calculate_Acceleration();

    if (acceleration > IMPACT_THRESHOLD)
    {
        HAL_Delay(ALERT_DELAY_MS);

        MPU6050_Read();
        acceleration = Calculate_Acceleration();

        if (acceleration > IMPACT_THRESHOLD)
        {
            alert_triggered = 1;
        }
    }

    if (alert_triggered)
    {
        HAL_GPIO_WritePin(
            GPIOA,
            GPIO_PIN_5,
            GPIO_PIN_SET
        );
    }
}

int main(void)
{
    HAL_Init();

    SystemClock_Config();
    MX_GPIO_Init();
    MX_I2C1_Init();

    MPU6050_Init();

    while (1)
    {
        Accident_Detection();

        HAL_Delay(100);
    }
}
