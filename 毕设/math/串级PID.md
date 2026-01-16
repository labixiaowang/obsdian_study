- 比例P：反应快，为系统主要控制元素。加大P可以加快反应速度，但是会引起振荡。
- 积分I：消除静差，但是会引入滞后环节。怎么理解呢，静差就是在四轴稳定时，和理想的飞-行角度还有误差。 
- 微分D：抑制输出变化过快，防止振荡。 有刷小四轴P可以做到很大（反应很快），但是会引起振荡，P和D良好的配合可以起到很好的效果。

![[角度角加速度串级PID原理.png]]
## PID代码部分
### `PID控制结构体(PidObject)`
```c
typedef volatile struct
{
	float desired;        // 设定目标值(角速度/角加速度)
	float offset;         // 常量补偿
	float prevError;      //上一次误差
	float integ;          // 积分值 integral
	float kp;           
	float ki;           
	float kd;          
	float IntegLimitHigh;       // 积分上限
	float IntegLimitLow;        // 积分下限
	float measured;       // 测量值
	float out;            
	float OutLimitHigh;   // 输出上限
	float OutLimitLow;    // 输出下限
}PidObject;            //PID控制结构体
```

### `更新PID参数(pidUpdate)`
```c
void pidUpdate(PidObject* pid,const float dt)  // dt时间间隔
{
	 float error;
	 float deriv;
    error = pid->desired - pid->measured; //当前角度与实际角度的误差

    pid->integ += error * dt;	 //误差积分累加值
	
    deriv = (error - pid->prevError)/dt;  //前后两次误差做微分
	
    pid->out = pid->kp * error + pid->ki * pid->integ + pid->kd * deriv;//PID输出	
    pid->prevError = error;  //更新上次的误差
		
}
```

### `串级PID(CascadePID)`
```c
void CascadePID(PidObject* pidRate,PidObject* pidAngE,const float dt)  //串级PID
{	 
	pidUpdate(pidAngE,dt);    //先计算外环(角度)
	pidRate->desired = pidAngE->out;
	pidUpdate(pidRate,dt);    //再计算内环(角速度)
}
```

### `PID复位函数(pidRest)`
```c
/*
@param in: PidObject **pid     //PID 结构体指针数组的指针
		   const uint8_t len  // pid的个数
*/
void pidRest(PidObject **pid,const uint8_t len)  
{
	uint8_t i;
	for(i=0;i<len;i++)
	{
	  	pid[i]->integ = 0;
	    pid[i]->prevError = 0;
	    pid[i]->out = 0;
		pid[i]->offset = 0;
	}
}
```