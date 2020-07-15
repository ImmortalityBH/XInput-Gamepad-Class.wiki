**PUBLIC FUNCTIONS**      
**UINT getControllerID()**
This function return the ID of the current instance of the gamepad ranging 0-3.

**XINPUT_GAMEPAD* getGamepad()**
returns a pointer to the gamepad structure located in the private XINPUT_STATE member.

**bool isConnected()**
if the controller is not connected this method returns false.

**bool Update()**
normalizes axis input and applies deadzones.
if the controller is not connected this method returns false.

**void Vibrate(USHORT leftSpeed, USHORT rightSpeed)**
sets the speed of the left and right motors independently.
**void Vibrate(USHORT speed)**
sets a single speed for both motors

**void resetVibration()**
sets the speed of the motors back to zero.
NOTE: this function must be called to turn the motors off as there is no processing for this in the update function.
**bool isButtonPressed(UINT button)**

return true if the button placed in the parameter is pressed.
Here are the values to chose from:
`#define XINPUT_GAMEPAD_DPAD_UP          0x0001
#define XINPUT_GAMEPAD_DPAD_DOWN        0x0002
#define XINPUT_GAMEPAD_DPAD_LEFT        0x0004
#define XINPUT_GAMEPAD_DPAD_RIGHT       0x0008
#define XINPUT_GAMEPAD_START            0x0010
#define XINPUT_GAMEPAD_BACK             0x0020
#define XINPUT_GAMEPAD_LEFT_THUMB       0x0040
#define XINPUT_GAMEPAD_RIGHT_THUMB      0x0080
#define XINPUT_GAMEPAD_LEFT_SHOULDER    0x0100
#define XINPUT_GAMEPAD_RIGHT_SHOULDER   0x0200
#define XINPUT_GAMEPAD_A                0x1000
#define XINPUT_GAMEPAD_B                0x2000
#define XINPUT_GAMEPAD_X                0x4000
#define XINPUT_GAMEPAD_Y                0x8000
`
