THIS ENTRY IS A WIP!! Getting the distance from the Lidar-Lite is actually pretty easy once you have it hooked up right. The Python code is:

    import os, fcntl, time, struct

    f = os.open('/dev/i2c-7', os.O_RDWR)
    fcntl.ioctl(f, 0x0703, 0x62)
    try:
        while True:
            os.write(f, b'\x00\x04')
            time.sleep(0.0002)
            os.write(f, b'\x8f')
            dist = struct.unpack('>H', os.read(f, 2))[0]
            print(f"Distance: {dist} cm")
            time.sleep(0.0008)
    except KeyboardInterrupt:
        print("\nStopped")
    finally:
        os.close(f)

Note: I will need to expand on this code and include a way to pass the data around, and we need to develop an integrated circuit for the Lidar-Lite.