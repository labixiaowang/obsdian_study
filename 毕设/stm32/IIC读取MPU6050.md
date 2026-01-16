## 软件模拟IIC
---
- 使用软件模拟IIC的原因：稳定、可控、好调试、避免硬件 I²C 的坑。
- 在飞控、MPU6050、NRF、DIY 项目中，  软件 I²C 反而比硬件 I²C 更常见

### 软件 I²C 的核心优势

* 时序完全可控（最重要）MPU6050 **对 I²C 时序并不敏感**  软件 I²C 100%能跑
* 出问题可以“强行救回来”  , SDA 被 MPU 拉低 ,I²C 卡死
* 强行释放 SDA,飞控里这是“保命操作”
* 不占用硬件资源,调试极其方便
* MPU6050 非常适合软件 I²C



### IIC原理
---
**IIC初始化**
* 开始信号：SCL 为高电平时，SDA 由高电平向低电平跳变，开始传送数据。
* 结束信号：SCL 为高电平时，SDA 由低电平向高电平跳变，结束传送数据。
* 应答信号：接收数据的 IC 在接收到 8bit 数据后，向发送数据的 IC 发出特定的低电平脉冲，表示已收到数据。CPU 向受控单元发出一个信号后，等待受控单元发出一个应答信号，CPU 接收到应答信号后，根据实际情况作出是否继续传递信号的判断。若未收到应答信号，由判断为受控单元出现故障。这些信号中，起始信号是必需的，结束信号和应答信号，都可以不要。
### 软件模拟IIC代码
```C
#include "i2c.h"
#undef SUCCESS
#define SUCCESS 0
#undef FAILED
#define FAILED  1
// iic初始模拟软件初始化
/******************************************************************************
 * 函数名称: I2c_delay
 * 函数功能: I2c 延时函数
 * 入口参数: 无
 ******************************************************************************/
void I2c_delay()  {
    volatile unsigned char i = 2;
    while (i)
         i--;
}
/******************************************************************************
 * 函数名称: I2c_Init
 * 函数功能: I2c  GPIO初始化
 * 入口参数: 无
 ******************************************************************************/
 void IIC_Init(void)  
{
    GPIO_InitTypeDef GPIO_InitStrucSUCCESS;
		RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOB , ENABLE);  /*打开际敝*/
	    
    GPIO_InitStrucSUCCESS.GPIO_Pin = SCL_PIN | SDA_PIN;  /*同时配置两个时钟*/
    GPIO_InitStrucSUCCESS.GPIO_Speed = GPIO_Speed_50MHz;
    GPIO_InitStrucSUCCESS.GPIO_Mode = GPIO_Mode_Out_OD; /*开漏输出*/
    GPIO_Init(IIC_GPIO, &GPIO_InitStrucSUCCESS);
}

/******************************************************************************
 * 函数名称: I2c_Start
 * 函数功能: I2c  起始信号
 * 入口参数: 无
 ******************************************************************************/
static uint8_t I2c_Start(void) //开始信号 SDA和SCL都置为高电平，SDA由高电平向低电平转换，准备开始读取
{
    SDA_H;         //GPIOB->BSRR = GPIO_Pin_7  PB7置为高电平   /*最初都为1（高电平）*/
    SCL_H;         //GPIOB->BSRR = GPIO_Pin_6  PB6置为高电平
		I2c_delay();
    if (!SDA_read)      // 检查SDA是否为高 /*确认SDA是1*/
        return FAILED;
    SDA_L;  // SDA拉低
    I2c_delay();
    if (SDA_read)
        return FAILED;
    SCL_L;             /*SCL拉低开始读取*/
    I2c_delay();
    return SUCCESS;
}

/******************************************************************************
 * 函数名称: I2c_Stop
 * 函数功能: I2c  停止信号
 * 入口参数: 无
 ******************************************************************************/
static void I2c_Stop(void)  // SCL 为高电平时，SDA 由低电平向高电平跳变，结束传送数据
{
    SCL_L;
    I2c_delay();
    SDA_L;
	I2c_delay();
    I2c_delay();
    SCL_H;
	I2c_delay();
    SDA_H;
    I2c_delay();
}

/******************************************************************************
 * 函数名称: I2c_Ack
 * 函数功能: I2c  产生应答信号
 * 入口参数: 无
 ******************************************************************************/
static void I2c_Ack(void)  //主机读多个字节时，告诉从机继续发送
{
    SCL_L;
    I2c_delay();
    SDA_L;
    I2c_delay();
    SCL_H;
	I2c_delay();
	I2c_delay();
	I2c_delay();
    I2c_delay();
    SCL_L;
    I2c_delay();
}

/******************************************************************************
 * 函数名称: I2c_NoAck
 * 函数功能: I2c  产生NAck
 * 入口参数: 无
 ******************************************************************************/
static void I2c_NoAck(void) //主机读多个字节时，告诉从机不用继续发送
{
    SCL_L;
    I2c_delay();
    SDA_H;
    I2c_delay();
    SCL_H;
	I2c_delay();
	I2c_delay();
	I2c_delay();
    I2c_delay();
    SCL_L;
    I2c_delay();
}

/*******************************************************************************
 *函数名称:	I2c_WaitAck
 *函数功能:	等待应答信号到来
 *返回值：   1，接收应答失败
 *           0，接收应答成功
 *******************************************************************************/
static uint8_t I2c_WaitAck(void)   //判断从机是否应答
{
    SCL_L;
    I2c_delay();
    SDA_H;
    I2c_delay();
    SCL_H;
	I2c_delay();
	I2c_delay();
    I2c_delay();
	
    if (SDA_read) {
        SCL_L;
        return FAILED;
    }
    SCL_L;
    return SUCCESS;
}

/******************************************************************************
 * 函数名称: I2c_SendByte
 * 函数功能: I2c  发送一个字节数据
 * 入口参数: byte  发送的数据
 ******************************************************************************/
static void I2c_SendByte(uint8_t byte)
{
    uint8_t i = 8;
    while (i--) {
        SCL_L;
        I2c_delay();
        if (byte & 0x80)
            SDA_H;
        else
            SDA_L;
        byte <<= 1;
        I2c_delay();
        SCL_H;
		I2c_delay();
		I2c_delay();
		I2c_delay();
    }
    SCL_L;
}

/******************************************************************************
 * 函数名称: I2c_ReadByte
 * 函数功能: I2c  读取一个字节数据
 * 入口参数: 无
 * 返回值	 读取的数据
 ******************************************************************************/
static uint8_t I2c_ReadByte(void)
{
    uint8_t i = 8;
    uint8_t byte = 0;

    SDA_H;
    while (i--) {
        byte <<= 1;
        SCL_L;
        I2c_delay();
		I2c_delay();
        SCL_H;
		I2c_delay();
        I2c_delay();
		I2c_delay();
        if (SDA_read) {
            byte |= 0x01;
        }
    }
    SCL_L;
    return byte;
}

/******************************************************************************
 * 函数名称: i2cWriteBuffer
 * 函数功能: I2c       向设备的某一个地址写入固定长度的数据
 * 入口参数: addr,     设备地址
 *           reg，     寄存器地址
 *			 len，     数据长度
 *			 *data	   数据指针
 * 返回值	 1
 ******************************************************************************/
int8_t IIC_Write_Bytes(uint8_t addr,uint8_t reg,uint8_t *data,uint8_t len)
{
    int i;
    if (I2c_Start() == FAILED)
        return FAILED;
    I2c_SendByte(addr);
    if (I2c_WaitAck() == FAILED) {
        I2c_Stop();
        return FAILED;
    }
    I2c_SendByte(reg);
    I2c_WaitAck();
    for (i = 0; i < len; i++) {
        I2c_SendByte(data[i]);
        if (I2c_WaitAck() == FAILED) {
            I2c_Stop();
            return FAILED;
        }
    }
    I2c_Stop();
    return SUCCESS;
}
int8_t IIC_Read_One_Byte(uint8_t addr,uint8_t reg)
{
	uint8_t recive = 0;
    if (I2c_Start() == FAILED)
        return FAILED;
    I2c_SendByte(addr);
    if (I2c_WaitAck() == FAILED) {
        I2c_Stop();
        return FAILED;
    }
    I2c_SendByte(reg);
    I2c_WaitAck();
	I2c_Stop();
    I2c_Start();
	I2c_SendByte(addr+1);
    if (I2c_WaitAck() == FAILED) {
        I2c_Stop();
        return FAILED;
    }
	recive = I2c_ReadByte();
	 I2c_NoAck();
	I2c_Stop();
	return recive;
}

/*****************************************************************************
 *函数名称:	i2cWrite
 *函数功能:	写入指定设备 指定寄存器一个字节
 *入口参数： addr 目标设备地址
 *		     reg   寄存器地址
 *		     data 读出的数据将要存放的地址
 *******************************************************************************/
int8_t IIC_Write_One_Byte(uint8_t addr,uint8_t reg,uint8_t data)
{
    if (I2c_Start() == FAILED)
        return FAILED;
    I2c_SendByte(addr);
    if (I2c_WaitAck() == FAILED) {
        I2c_Stop();
        return FAILED;
    }
    I2c_SendByte(reg);
    I2c_WaitAck();
    I2c_SendByte(data);
    I2c_WaitAck();
    I2c_Stop();
    return SUCCESS;
}

int8_t IIC_read_Bytes(uint8_t addr,uint8_t reg,uint8_t *data,uint8_t len)
{
    if (I2c_Start() == FAILED)
        return FAILED;
    I2c_SendByte(addr);
    if (I2c_WaitAck() == FAILED) {
        I2c_Stop();
        return FAILED;
    }
    I2c_SendByte(reg);
    I2c_WaitAck();
	I2c_Stop();
    I2c_Start();
    I2c_SendByte(addr+1);
    if (I2c_WaitAck() == FAILED) {
        I2c_Stop();
        return FAILED;
    }
    while (len) {
        *data = I2c_ReadByte();
        if (len == 1)
            I2c_NoAck();
        else
            I2c_Ack();
        data++;
        len--;
    }
    I2c_Stop();
    return SUCCESS;
}

```


## I²C 读 MPU6050 的完整流程（寄存器级）

### 核心函数
```c
int8_t IIC_read_Bytes(uint8_t addr,uint8_t reg,uint8_t *data,uint8_t len)
```

### 实际时序
```c
START → 设备地址 + 写 (0xD0) → ACK → 寄存器地址 (如 0x3B) → ACK → STOP → START → 设备地址 + 读 (0xD1) → ACK → 连续读取 N 字节 → 最后 1 字节 NACK → STOP`
```
---

### MPU6050 数据读取
```c
#define Acc_Read()  
IIC_read_Bytes(MPU6050_ADDRESS, 0x3B, buffer, 6)
#define Gyro_Read() 
IIC_read_Bytes(MPU6050_ADDRESS, 0x43, &buffer[6], 6)`
```

| 寄存器       | 含义      |
| --------- | ------- |
| 0x3B~0x40 | 加速度 XYZ |
| 0x43~0x48 | 角速度 XYZ |

---

### 原始数据拼接（16 位）

```c
pMpu[i] = ((int16_t)buffer[i<<1] << 8) | buffer[(i<<1)+1];
```
含义：
- 高字节在前
- 拼成 **有符号 int16**

---

### 校准（Offset）在读取中的作用

### 校准值来源

```c
FLASH_read(MpuOffset, 6);
```
### 实际补偿

```c
pMpu[i] -= MpuOffset[i];
```

效果：

- 消除零偏
- 防止“静止漂移”

---

## 读取后的滤波处理（你代码里的）

### 加速度：一维卡尔曼

```c
kalman_1(&ekf[i], (float)pMpu[i]);
```

### 角速度：一阶低通

```c
pMpu[i] = last * (1 - factor) + now * factor;
```