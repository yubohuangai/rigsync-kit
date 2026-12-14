# RigSync kit

## Phone-led configuration

1. Turn on phone 1's hotspot. Its default password is 11111111.
2. Connect the other phones' Wi-Fi to phone 1's hotspot.
3. Open the RigSync app on phone 1 and tap **launch**.
4. Adjust the exposure time and ISO to suit the scene.
5. Tap **start recording** to record, and tap **stop** to stop recording.
6. After data collection, connect each phone to a computer and transfer its data. Then have your AI agent use this
   repository ([docs/FORMAT.md](docs/FORMAT.md)) to post-process and synchronize the data.

![Leader in standby](docs/img/leader-standby.png)

## Pi-led configuration

1. With more than 11 phones, use the Raspberry Pi as the base station.
2. Plug the Wi-Fi adapter into the Pi, then power on the Pi. Its Wi-Fi network is **syncbench**, and the password is
   11111111.
3. Connect your own device, such as a laptop or an iPad, to **syncbench**, and open the console page at
   <http://10.73.0.1:8080>.
4. Connect every phone's Wi-Fi to **syncbench**. Then follow steps 3 to 6 of the phone-led configuration, with the
   console page in place of phone 1's app.

## License

MIT, see [LICENSE](LICENSE). The app itself is not part of this repository; it is a fork of
[RecSync-android](https://github.com/MobileRoboticsSkoltech/RecSync-android).
