
- UART是一种串行的，异步通信总线，可以实现全双工发送和接受
## 1、两个接口


| Tx（Transmit） | 数据发送引脚 |
| ------------ | ------ |
| Rx (Receive) | 数据接收引脚 |


### 通信基础
#### 串行通信
* 一字节的数据通过八根线传输
![[串行通信.jpg]]

#### 并行通信
- 一字节的数据通过一根线传输
![[并行通信.jpg]]

#### 半双工和全双工
![[全半双工.jpg]]

#### 波特率
串口通信速率：每秒发送多少bit,   单位：dps





## 2、串口发送数据
发送数字：8421码 `uint_8`
发送字符：ASCII码 `uint_16`
### UART帧格式

- 数据线空闲时必须是高电平
- 起始位是低电平
![[UART帧格式.jpg]]

![[stm32基础/jpg/串口发送数据.jpg]]

![[8位或9位数据(有无校验位).jpg]]
![[奇偶校验.jpg]]
* 奇校验：检查1的数量是不是奇数
* 偶校验：检查1的数量是不是偶数

## 3、UART
### `UART模块`
![[usart模块.jpg]]

![[波特率.jpg]]
![[USART接口.jpg]]
-  **一般用不上硬件流控和同步时钟**


```c
RCC_APB2PerihClockCmd(RCC_APB2Periphz_USART1,ENABLE); // 开启时钟

USART_InitTypeDef USART_InitStruct;

USART_InitStruct.USART_BuadRate = 115200;//串口波特率
USART_InitStructure.USART_WordLength = USART_WordLength_8b;//字长为8位数据格式
USART_InitStructure.USART_StopBits = USART_StopBits_1;//一个停止位
USART_InitStructure.USART_Parity = USART_Parity_No;//无奇偶校验位
USART_InitStructure.USART_HardwareFlowControl = USART_HardwareFlowControl_None;//无硬件数据流控制  
USART_InitStructure.USART_Mode = USART_Mode_Rx | USART_Mode_Tx;	//收发模式

USART_Init(USART1, &USART_InitStructure);
```

### 为串口初始化引脚
- usart对应引脚：[[stm32f10xxx参考手册.pdf#page=119&selection=323,0,324,7|stm32f10xxx参考手册, 页面 119]]

![[usart重印射.png]]

- 使用PA9和PA10
```c
GPIO_InitTypeDef GPIO_InitStructure;/* 使能GPIOA时钟时钟 */
RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOA, ENABLE);
// Tx PA9 
GPIO_InitStructure.GPIO_Pin = GPIO_Pin_9;
GPIO_InitStructure.GPIO_Speed = GPIO_Speed_10MHz;  // 最大速度
GPIO_InitStructure.GPIO_Mode = GPIO_Mode_AF_PP;    // 复用输出推挽模式
GPIO_Init(GPIOA, &GPIO_InitStructure);

// Rx PA10
RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOA, ENABLE);
GPIO_InitStructure.GPIO_Pin = GPIO_Pin_10;
GPIO_InitStructure.GPIO_Mode = GPIO_Mode_IPU;
GPIO_Init(GPIOA, &GPIO_InitStructure);
```

* 复用引脚PB6和PB7
```c
RCC_APB2PeriphClockCmd(RCC_APB2Periph_AFIO, ENABLE);
// USART1 重映射到 PB6, PB7
GPIO_PinRemapConfig(GPIO_Remap_USART1, ENABLE);
RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOB, ENABLE);
// Tx PB6 
GPIO_InitStructure.GPIO_Pin = GPIO_Pin_6;
GPIO_InitStructure.GPIO_Speed = GPIO_Speed_10MHz;  // 最大速度
GPIO_InitStructure.GPIO_Mode = GPIO_Mode_AF_PP;    // 复用输出推挽模式
GPIO_Init(GPIOA, &GPIO_InitStructure);

// Rx PB7
RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOB, ENABLE);
GPIO_InitStructure.GPIO_Pin = GPIO_Pin_7;
GPIO_InitStructure.GPIO_Mode = GPIO_Mode_IPU;
GPIO_Init(GPIOA, &GPIO_InitStructure);
```

### 串口发送数据
![[串口发送数据 1.jpg]]
当字节4全部移走时，tex置为1，开始发送下一个字节。





```c
// @action: 使用串口一次性发送多个字节
// @param in: pData;要发送的数据 size;字节数量
void My_Usart_SentBytes(USART_TypeDef *USARTx, uint8_t *pData ,uint16_t size)
{
	for(uint32_t i=0 ; i<size ; i++)
	{
		// 1;等待发送数据寄存器空
		while(USART_GetFlagStatus(USART1, USART_FLAG_TEX) == RESET);
		//2;将要发送的数据写入发送数据寄存器
		USART_SendData(USARTx , pData[i]);
	}
	// 3;等待数据发送完成
	while(USART_GetFlagStatus(USART1 , USART_FLAG_TC) == RESET);
}
```
