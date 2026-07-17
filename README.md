# Petrol_pumpmeter_simulator
A fully hardware based digital petrol pump simulator built using standard TTL logic ICs no microcontroller, no software, pure digital logic design.
The idea is simple the customer presses a button for every ₹100 they want to spend, confirms the amount, and the circuit automatically dispenses the equivalent fuel in litres and stops on its own when done.

# What it does:
1. Customer presses a ₹100 button to enter amount (each press = 1 litre at ₹100/litre)
2. 7-segment display shows litre count live as they press
3. CLEAR button resets if they made a mistake
4. CONFIRM locks the amount.
5. START begins dispensing counter counts down 1 litre per second.
6. When it hits zero the circuit stops automatically no manual intervention needed.
7. Three LEDs show what mode the system is in throughout.

# How it actually works

The core of the circuit is an IC 74193 a 4-bit up-down counter. During entry it counts up with each button press. During dispensing a 555 timer running at 1Hz drives it down one step per second.
A D flip-flop (IC 7476) stores whether the system is in entry mode or dispensing mode. This is what blocks the input button after confirm is pressed an AND gate physically cuts the signal path.
When the counter reaches zero a chain of NOR gates (IC 7402) watching all four output bits detects it and cuts the clock automatically. That is what stops the pump — pure hardware logic, no code.

I actually went through two designs before landing on the final one.
Version 1 was built in Proteus 8 and used 74LS194 shift registers with a 74LS147 encoder for input. It worked but was complicated to wire up and harder to expand.
