-Isosceles trapezoid linear motion with equal acceleration and deceleration.
-Isosceles trapezoid is a symmetrical "equal sides & slops" trapezoid
The problem: Find the time that it takes to travel the distance d , when acceleration a and maximum possible speed v are known.


![Isosceles Trapezoid Motion](https://github.com/YuryENG/Physics/blob/master/Untitled.png)

d - distance to travel

d_fs−distance to full speed

t_v  −time traveled at full speed

a - acceleration / deceleration 

v - maximum velocity 

Tacc - time to achieve maximum velocity

Tdcc - time to stop completely

Tfs  - time to full speed = Tacc = Tdcc


Since acceleration = deceleration , the time Tacc=Tdcc

	1. Time that takes to achieve maximum velocity (Tacc)
	Tfs=v/a
	
	2. Distance traveled during full acceleration and deceleration
	d_fs=(a∙(Tfs)^2)/2
	Since acceleration and deceleration are the same, total distance is double, 
        and total time is double
	
	3. Check the required distance to travel 
		Distance to travel is greater than distance that 
                takes to accelerate and decelerate
		If  ( d > 2∙d_fs) 
		
		t_v=(d−2∙d_fs)/v
		
		Return total time: 2∙d_fs+t_v
		
		When the distance is too short for traveling at constant velosity
		If  ( d <= 2∙d_fs)
		
		
		
		Return total time: 2∙√(d/a)
		
		
		Note: if acceleration and deceleration are different 
                then this cannot be used


