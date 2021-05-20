**_IMPORTANT: THE PROTOCOL WILL BE SUBJECT TO CHANGE_**

**Communication example:**

{From}{To}{Head}{Body}{End}

{From}{To}{Head 1}{Body 1}{Head 2}{Body 2}…{Head n}{Body n}{End}

Unit From/To | Hexadecimal
-------------|-------------
Arduino | 00 
Raspberry Pi | 01
Backend | 02 
App | 03
Arduino planner | 04 


Head | Hexadecimal 
-----|-------------
Event | 10
Position X | 11 
Position Y | 12
Ultrasonic data | 13
Line Follower data | 14
Drive State | 15 
Drive Command | 16
Connection With WebSocket | 17 

Body | Hexadecimal
-----|-------------
Collision | 20
On the line | 21
Position | 00 - FF
Automatic driving turned on | 22
Manual driving turned on | 23
Test | 24 
Up Pressed | 30
Right Pressed | 31
Down Pressed | 32
Left Pressed | 33
Up Released | 40
Right Released | 41
Down Released | 42
Left Released | 43
Check Connected | 44
Connected | 45
Not Connected | 46
No Collision | 47
Initialized | 50

Unit | End symbol 
-----|------------
From Raspberry Pi | >< 
From Arduino | > 
From App |
