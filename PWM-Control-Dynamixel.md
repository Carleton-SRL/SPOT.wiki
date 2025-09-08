import time
import sys
import msvcrt
from dynamixel_sdk import *  # Uses Dynamixel SDK library
import scipy.io
import numpy as np

# Control table addresses for MX-28 (Protocol 2.0)
ADDR_PWM = 100  # Goal PWM address
ADDR_PRESENT_POSITION = 132  # Present Position address
ADDR_TORQUE_ENABLE = 64  # Torque Enable address for MX-28 (Protocol 2.0)
PROTOCOL_VERSION = 2.0
DXL_ID = 4  # Change to your Dynamixel ID
BAUDRATE = 57600
DEVICENAME = 'COM3'

# PID parameters
KP = 0.5
KI = 0.01
KD = 0.1

TORQUE_ENABLE = 1
TORQUE_DISABLE = 0

desired_position = 4000  # Example desired position (center for 12-bit encoder)

# Initialize PortHandler and PacketHandler
portHandler = PortHandler(DEVICENAME)
packetHandler = PacketHandler(PROTOCOL_VERSION)

# Data storage
positions = []
velocities = []
pwm_commands = []
errors = []
timestamps = []
times = []

def getch():
    return msvcrt.getch().decode()

def main():
    if not portHandler.openPort():
        print('Failed to open the port')
        sys.exit()
    if not portHandler.setBaudRate(BAUDRATE):
        print('Failed to set baudrate')
        sys.exit()
    print('Connected to Dynamixel on', DEVICENAME)

    # Enable torque
    dxl_comm_result, dxl_error = packetHandler.write1ByteTxRx(portHandler, DXL_ID, ADDR_TORQUE_ENABLE, TORQUE_ENABLE)
    if dxl_comm_result != COMM_SUCCESS:
        print('Comm error (torque enable):', packetHandler.getTxRxResult(dxl_comm_result))
        sys.exit()
    elif dxl_error != 0:
        print('DXL error (torque enable):', packetHandler.getRxPacketError(dxl_error))
        sys.exit()

    integral = 0
    prev_error = 0
    prev_position = None
    prev_time = None
    try:
        start_time = time.time()
        while True:
            now = time.time()
            # Read present position (4 bytes, unsigned int)
            pos_result, comm_result, pos_error = packetHandler.read4ByteTxRx(portHandler, DXL_ID, ADDR_PRESENT_POSITION)
            if comm_result != COMM_SUCCESS:
                print('Comm error:', packetHandler.getTxRxResult(comm_result))
                continue
            elif pos_error != 0:
                print('DXL error:', packetHandler.getRxPacketError(pos_error))
                continue
            present_position = pos_result
            # PID control
            error = desired_position - present_position
            integral += error
            derivative = error - prev_error
            pid_output = KP * error + KI * integral + KD * derivative
            prev_error = error
            # Clamp PWM output to valid range (-885 to 885 for MX-28)
            pwm_value = int(max(min(pid_output, 885), -885))
            # Write PWM value
            dxl_comm_result, dxl_error = packetHandler.write2ByteTxRx(
                portHandler, DXL_ID, ADDR_PWM, pwm_value & 0xFFFF)
            if dxl_comm_result != COMM_SUCCESS:
                print('Comm error:', packetHandler.getTxRxResult(dxl_comm_result))
            elif dxl_error != 0:
                print('DXL error:', packetHandler.getRxPacketError(dxl_error))
            # Compute velocity (difference over time)
            if prev_position is not None and prev_time is not None:
                velocity = (present_position - prev_position) / (now - prev_time)
            else:
                velocity = 0.0
            prev_position = present_position
            prev_time = now
            # Save data
            positions.append(present_position)
            velocities.append(velocity)
            pwm_commands.append(pwm_value)
            errors.append(error)
            timestamps.append(now)
            times.append(now - start_time)
            print(f'Pos: {present_position}, Vel: {velocity:.2f}, PWM: {pwm_value}, Error: {error}')
            time.sleep(0.02)
    except KeyboardInterrupt:
        print('\nShutting down...')
    finally:
        # Set PWM to 0 before exit
        packetHandler.write2ByteTxRx(portHandler, DXL_ID, ADDR_PWM, 0)
        # Disable torque
        packetHandler.write1ByteTxRx(portHandler, DXL_ID, ADDR_TORQUE_ENABLE, TORQUE_DISABLE)
        portHandler.closePort()
        print('Port closed.')
        # Save data to .mat file
        data = {
            'position': np.array(positions),
            'velocity': np.array(velocities),
            'pwm_command': np.array(pwm_commands),
            'error': np.array(errors),
            'timestamp': np.array(timestamps),
            'time': np.array(times)
        }
        scipy.io.savemat('dynamixel_data.mat', {'data': data})
        print('Data saved to dynamixel_data.mat')

if __name__ == '__main__':
    main()
