# SWYNEX-Control-logic-sketch
Control Logic Sketch - Automated Colour Sorting System

Project: Automated Conveyor-Based Colour Sorting System
Internship: SWYNEX Technologies - Task 2

1. Inputs
- IR Sensor: Detects whether an item has arrived
- Colour Sensor (TCS3200): Detects item colour - Red / Green / Blue / Unknown
- START Button: To start the system
- STOP Button: To stop the system
- Emergency Stop: To stop the system immediately in case of any problem

2. Outputs
- Conveyor Motor (DC Motor): Runs / Stops the belt
- Servo Motor / Diverter Arm: Pushes the item into the correct bin
- LEDs: Red / Green / Blue LED - Shows which colour was sorted
- Buzzer: Beeps on wrong colour or error
- Dashboard Count: Red = 0, Green = 0, Blue = 0, Reject = 0

3. States
1. IDLE - System is OFF, waiting for START
2. CONVEYOR_RUN - Belt is running, waiting for item
3. DETECT - Item reached sensor, Belt stopped, Colour Sensor reading colour
4. DECIDE - Microcontroller (ESP32) decides based on colour
5. SORT_RED - Servo moves to 0 degrees, item goes to Red Bin
6. SORT_GREEN - Servo moves to 90 degrees, item goes to Green Bin
7. SORT_BLUE - Servo moves to 180 degrees, item goes to Blue Bin
8. REJECT - Unknown colour, item goes to Reject Bin, Buzzer beeps
9. EMERGENCY_STOP - All motors stop immediately

4. Safety Stops
- If Emergency Stop is pressed, Conveyor + Servo stop immediately
- If no item is detected for more than 5 seconds, Belt stops automatically
- If Colour Sensor gives wrong reading, system will not stop, item goes to Reject Bin
- If Servo gets jammed, Motor stops and Buzzer turns ON

5. Pseudocode
START
  IF Emergency STOP = Pressed THEN STOP ALL
  IF START Button = Pressed THEN State = CONVEYOR_RUN

LOOP:
  Run Conveyor
  IF IR Sensor = Item Detected THEN
    Stop Conveyor
    Read Colour Sensor
    IF Colour = RED THEN Servo = 0 deg, Red Count + 1, Red LED ON
    ELSE IF Colour = GREEN THEN Servo = 90 deg, Green Count + 1, Green LED ON
    ELSE IF Colour = BLUE THEN Servo = 180 deg, Blue Count + 1, Blue LED ON
    ELSE Servo = Reject Position, Reject Count + 1, Buzzer ON
    Wait 1 Second
    Servo Back to Home
    Update Dashboard
  END IF
  IF STOP Button = Pressed THEN State = IDLE
END LOOP
