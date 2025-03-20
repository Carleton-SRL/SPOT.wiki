## Simulink
On the Simulink side, set up a subsystem with the following components. Note, these components are `UDP Receive`, `Demux`, `Mux`, and `Cast to Double`.

![image](https://github.com/user-attachments/assets/d0fe1348-96b6-4a12-b182-1c5547993aa7)

Users can set any port they want, so long as it matches the port on the sending-side of the communication pipeline and is not currently in use. For simplicity, we will assume the data is being sent as an array of data of type `single`. Lastly, the sample time can be set to the rate of the diagram. When using the SPOT diagram, this would be `baseRate`.

In the `Byte Unpack` block, users must set the output port dimensions and the output port data types. For this example where we want to convert 20 bytes of uint8 into our 5 singles, we will set the following:

Optionally, in this example the singles are then converted to doubles using the Simulink `Cast to Double` block.

## Jetson Orin
On the Orin computer, adding the code to send the data is quite straightforward. The Python code is as follows - **NOTE** that this code is assuming that RED is receiving the data. If you want to send the data to another platform, change the IP address in the socket creation line to match the IP of the device sending the data:

    # Import the relevant packages
    import socket
    import struct

    # Create the socket and assign the server address.
    sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
    server_address = ('192.168.1.110', 13761)

    # Enter some kind of loop, for example to capture and process frames
    while True:

        # [.... Other code goes here ]

        try:

            # Encode the data as a byte string
            data = bytearray(struct.pack("ffff", x, y, yaw, float(output[3])))

            # Send the data
            sock.sendto(data, server_address)

        except:
            print("Failed to Send Packet")

    # On program end, be sure to close the socket
    sock.close()
   
To add more data to send, simply add another 'f' to the data structure, and then add the data (ensuring it is a float) to the end of the struct.pack() function call. Be sure to also update the UDP receive and byte unpacking code in the Simulink diagram.


