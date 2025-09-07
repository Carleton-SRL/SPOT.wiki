If you are adding a new device to the SRL on a permanent or semi-permanent basis, you will likely want to assign a static IP address to the device. This can be done in the router options.

1. Ensure the new device is connected to the right WiFi network (`SRCL`).
2. Open up `Chrome` and in the favorites you should see `NETGEAR Router`. Click on it.

![image](https://github.com/Carleton-SRCL/SPOT/assets/68435427/6d28b95d-7476-41ed-881d-a7289f7c269b)

3. You may get a warning that the connection is not private. If so, click on `Advanced` and then `Proceed to www.routerlogin.net`.

![image](https://github.com/Carleton-SRCL/SPOT/assets/68435427/89b3af2d-dcb5-48bd-b02e-9cc8c847f431)

4. From the main page, navigate to the `ADVANCED` tab:

![image](https://github.com/Carleton-SRCL/SPOT/assets/68435427/a0827e19-d9a2-4899-9361-85b6c481e7e4)

5. Expand the `Setup` menu option, and then select `LAN Setup`:

![image](https://github.com/Carleton-SRCL/SPOT/assets/68435427/57d7305b-23c2-4cc2-855b-99a464dc41d5)

6. Scroll down until you see the `Add` option. Click on it.

![image](https://github.com/Carleton-SRCL/SPOT/assets/68435427/788734b0-717d-444e-9195-e244a6cf970c)

7. You will now see a menu for Address Reservation. The Address Reservation Table should should you any device currently connected to the network which does NOT have a static IP address. For any new devices, they should show up here.

![image](https://github.com/Carleton-SRCL/SPOT/assets/68435427/2d17c374-b573-42db-a8d8-91e5a3c29e78)

8. You can now either manually enter a static IP to use, or simply select the device you want to add (and use the currently assigned dynamic IP as the static IP).  If you are manually entering the information, then you simply enter a new IP address, then the MAC address of the device you are adding, and then a name (optional). Then, click on the `Add` button.

9. This will bring you back to the `LAN Setup` page, where you can now click on the `Apply` button to save the new device.

![image](https://github.com/Carleton-SRCL/SPOT/assets/68435427/b48caf52-f6e2-4c9c-93b6-45df2b4ab77a)

10. You may need to restart the device for the change to be reflected, but you should now be able to ping you device at the new address using the `ping` command in the Windows terminal:

![image](https://github.com/Carleton-SRCL/SPOT/assets/68435427/c4a7ad70-52f5-440d-8d2f-f9f714d8565c)

**[Click here to go HOME](https://github.com/Carleton-SRCL/SPOT/wiki)**
