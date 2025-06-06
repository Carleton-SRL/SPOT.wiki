THIS ENTRY IS A WIP!! Getting the distance from the Lidar-Lite is actually pretty easy once you have it hooked up right. The Python code is:

    import os
    import fcntl
    import time
    import struct
    import socket
    import math

    # Set up I2C
    f = os.open('/dev/i2c-7', os.O_RDWR)
    fcntl.ioctl(f, 0x0703, 0x62)

    # Set up UDP socket
    #sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
    #server_address = ('127.0.0.1', 25000)

    try:
        while True:
            os.write(f, b'\x00\x04')
            time.sleep(0.0002)
            os.write(f, b'\x8f')
            dist = struct.unpack('>H', os.read(f, 2))[0]

            # Convert to 32-bit float (single) and send
            dist_float = float(dist)
            #data = bytearray(struct.pack("f", dist_float))

            #sock.sendto(data, server_address)

            print(f"Distance: {dist_float:.2f} cm")

            sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
            server_address_red = ('192.168.1.110', 35678)
            server_address_black = ('192.168.1.111', 35678)
            server_address_blue = ('192.168.1.112', 35678)
            data = bytearray(struct.pack("f", dist_float))
            sock.sendto(data, server_address_red)
            sock.sendto(data, server_address_black)
            sock.sendto(data, server_address_blue)

            time.sleep(0.0008)
    except KeyboardInterrupt:
        print("\nStopped")
    finally:
        os.close(f)
        sock.close()

Note: I will need to expand on this code and include a way to pass the data around, and we need to develop an integrated circuit for the Lidar-Lite.