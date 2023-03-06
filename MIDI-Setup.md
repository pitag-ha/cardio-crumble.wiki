# MacOS

A simple MIDI setup on MacOS is to use the freely available [GarageBand](https://www.apple.com/mac/garageband/) program.

Once installed, you will first need to setup a virtual MIDI port `cardio-crumble` can use to send MIDI data to GarageBand.

Follow the guide [here](https://medium.com/@keybaudio/virtual-midi-devices-on-macos-a45cdbdffdaf) to do so.

Once the setup is done, your new hub should appear in the list of devices `cardio-crumble list_devices` should return.

```shell
$ dune exec bin/main.exe list_devices
...
device 11
      name: IAC Driver Hub
 interface: CoreMIDI
     input: false
    output: true

```

You can then open GarageBand, and start a new project.

Select a *Software Instrument* project.

![Screenshot 2023-03-06 at 22 03 56](https://user-images.githubusercontent.com/146049/223230451-b18de3ce-db0f-410b-ac62-b3db70f42cf7.png)

If everything went well, you will then be met with a default project, with one track set up with a virtual Piano instrument, and running `cardio-crumble` using the device ID associated with your newly created MIDI port will trigger notes on said instrument.

Have fun!


