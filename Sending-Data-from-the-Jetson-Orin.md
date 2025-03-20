## Simulink
On the Simulink side, set up a subsystem with the following components. Note, these components are `UDP Receive`, `Demux`, `Mux`, and `Cast to Double`.

![image](https://github.com/user-attachments/assets/921b6a83-e08c-4535-b186-8f85d92a0a0a)

In the `UDP Send` block, users can set any port they want, so long as it matches the port on the sending-side of the communication pipeline (see below) and is not currently in use. For simplicity, we will assume the data is being sent as an array of data of type `single`. Lastly, the sample time can be set to the rate of the diagram. When using the SPOT diagram, this would be `baseRate`. Optionally, in this example the singles are then converted to doubles using the Simulink `Cast to Double` block.

## Jetson Orin
On the Orin computer, adding the code to send the data is quite straightforward. Below is a sample script that can be used to send data from a Linux computer to a remote computer over UDP. In this sample, the IP address is set to `127.0.0.1` -- this sample will only send data to the same computer that is running the code. This is useful for debugging, as you can run code to receive this data (in Python or Simulink) on the same computer that is sending the data, which will make finding problems easier. To use this code to send data to a remote computer, simply change the IP address.

    import socket
    import struct
    import time
    import math

    sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
    server_address = ('127.0.0.1', 13761)

    while True:

        time_now = time.time()

        try:

            data = bytearray(struct.pack("ffff", math.sin(time_now), math.cos(time_now), math.tan(time_now), time_now))
            sock.sendto(data, server_address)
            print("Data sent!")

        except Exception as e:
            print(e)
            break

    sock.close()
   
To add more data to send, simply add another 'f' to the data structure, and then add the data (ensuring it is a float) to the end of the struct.pack() function call. Be sure to also update the UDP receive and byte unpacking code in the Simulink diagram. The sample Python script and a corresponding Simulink diagram to receive the data can be downloaded here:

[Download Here](https://www.dropbox.com/scl/fi/ibzm96uu17w3c1ng9wcvu/simple_UDP_example.zip?rlkey=0vjank1b8pifhjtglhrn2ce74&st=kob8uxuv&dl=0)
