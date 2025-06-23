> [!NOTE]
> There is a know issue with jerk acceleration where jog commands may take a long time to complete. Work is ongoing to fix this.

## Traditional grblHAL motion planning

grblHAL translates g-code into motion using a multi buffer system. 

The first buffer is the characterbuffer, that stores the plain text g-code commands received from the sender.
After that the code is translated into movement blocks. 
Each line results in one block and is considered to be a trapezoidal movement, which means it generally consists of acceleration, cruise and deceleration.

![Trapezoidal movement phases - Acceleration, Cruise and Deceleration](https://media.discordapp.net/attachments/1166893646029787156/1386697916864921610/Speed_Time_Graph.png?ex=685aa692&is=68595512&hm=13984fc0e2d25d7ab20cecd06ff8b235b5ab7395462f3c55fcf130b348c64587)

These blocks then get divided into smaller segments that the stepper interrupt loop can check out to convert into physical steps. 

![Trapezoidal movement divided in segments](https://media.discordapp.net/attachments/1166893646029787156/1386697917175435375/Speed_Time_Segments.png?ex=685aa693&is=68595513&hm=a78bb22ead284f828532468df2a5cdf21451afa99fc87bf3bce28e43a692f097)

The problem with trapezoidal movement is, that physics doesnt like sudden jumps to full acceleration values. Mass and with that inertia are resisting the movement at first. This generates are "torque wall" at the start of every movement that has a direction or speed change.
Jerk acceleration smoothes out that wall so the machine starts with low values of acceleration to get things moving before starting to ramp up to the max acceleration value.

## Implementing jerk into grblHAL

To implement this easing into the movements into grblHAL the current implementation does a few things.

![Jerk limited movement graph](https://media.discordapp.net/attachments/1166893646029787156/1386697916269334528/Jerk_Profile.png?ex=685aa692&is=68595512&hm=710c9d12fffa9e74829dac668e47dcde37b5890fdafdb29ba171da6359376e18)

**First:** The acceleration value that the movement segments use is dependent on the segment that came before it.

**Second:** A proper jerk acceleration also demands that we not only ease into the acceleration ramp but also out of it. Ideally acceleration should be zero or very close to zero when reaching the end of the acceleration / deceleration part of a movement block. To achive this the segments now also calculate the remaining distance to the end of the acceleration ramp and start decreasing the acceleration when the distance to the end of ramp is less than the distance neede to get to zero acceleration.

**Third:** Since jerk acceleration takes longer to execute due to the ramp up and ramp down of the acceleration at the start and end of a ramp we need to adjust the acceleration value the planner uses so it still calculates reasonable entry speeds, exit speeds and time's to decelerate/accelerate. 
There are two general cases which we'll call the slow speed regime and the high speed regime:

* slow speed regime: incomplete jerk ramp (max acceleration is not reached)

* high speed regime: complete jerk ramp + time at max acceleration to reach programmed movement rates

![Comparison of acceleration between jerk limited and trapezoidal movement](https://media.discordapp.net/attachments/1166893646029787156/1386697917464580236/Trap_vs_Jerk.png?ex=685aa693&is=68595513&hm=7f213545d0ee78df9faa4501e14f23be4874e47a1dc1b752e52a3a098cbc54f0)

If jerk acceleration is enabled, each individual machine will need to be tuned for all three of the max speed, max acceleration and jerk values. 
Max speed and max acceleration will still work as with the traditional trapezoidal motion planner in giving quicker movements.
Adjusting jerk for higher values will give a more aggresive acceleration, lower values with give a more smooth movement. 
The general recommendation is to start with a jerk setting of 10 times the acceleration and tune from there for the specific machine until you have found a desireable motion profile.

Note: Due to the segment implementation we're not doing a smooth ramp up or down. The profile generated is quantized and most accruately described as stairsteps up to the maximumg acceleration value. For our usecase this is usually more than accurate enough.

![Discrete steps of increasing acceleration layed over a smooth jerk limited curve](https://media.discordapp.net/attachments/1166893646029787156/1386697916546027520/Jerk_Steps.png?ex=685aa692&is=68595512&hm=fa736ddf519381c2b7297d39beb0ab263422cb8d1652b16b24447292c449762b)


## Influence of ACCELERATION_TICKS_PER_SECOND

grblHAL has an additional compiletime option that influences jerk acceleration more severly than the original trapezoidal movement planner: `ACCELERATION_TICKS_PER_SECOND`. 
As the name suggest this setting governs how long the individual segments that the movement blocks are broken down to are.
With the default value of 100 `ACCELERATION_TICKS_PER_SECOND` the segments are 10ms long. Higher values will have dramatic effect on the jerk calculations giving more fine control over the ramp and enabling higher working jerk settings. 
Since the jerk steps over the segments are quantized it is possible to set the jerk value so high that you basically end back up at a trapezoidal movement since it only takes one segment to reach the max value of acceleration. This should be avoided.

![Illustration of acceleration steps with increasing ACCELERATION_TICKS_PER_SECOND values](https://media.discordapp.net/attachments/1166893646029787156/1386697915983986699/Accel_Ticks.png?ex=685aa692&is=68595512&hm=2208404bb68fe971d6d4f954821122ccc6c22147aa595f0cbb06a3d7ffa7ecc5)

Note: If you change the `ACCELERATION_TICKS_PER_SECOND` setting you will also want to adjust the `SEGMENT_BUFFER` value to a higher value so the segment generation code doesnt have to come back to it all the time. 40-50ms of segment buffer time should be considered the minimum to give the other parts of grblHAL time to complete their tasks.

These settings can be found in the config.h file of grblHAL.
