# AT-D578UV Software Mic wiki
The AT-D578UV software mic is a software-based solution that emulates the functionality of the physical microphone for the AT-D578UV radio. It utilizes hex codes that correspond to the button presses on the hand microphone to control the radio's operations.

To capture the hex codes, traffic on the wire between the radio and the physical microphone was sniffed. The communication traffic was intercepted to determine the specific hex codes associated with each physical mic button press. These hex codes represent commands that control various features of the radio, such as zone and channel selection, menu browsing, VFO switching, PTT control, and more.

By emulating the hand microphone's functionality through software, the AT-D578UV software mic provides users with an alternative interface to control the radio. This software-based approach offers flexibility and customization options that may not be available with the physical microphone. This also allows the radio to be used without changing the mic control setting from UART to Volt detection.

## Code Demo
[![YouTube Video Link](https://github.com/jrobertfisher/AT-D578UV-software-mic/assets/21964794/17ccc1b7-55b2-4fc2-b666-d7d120d9d352)](https://youtu.be/svg36ozi_6Y)

## Homebrew Cable
This work uses a [digirig](https://digirig.net/) and requires the following homebrew cable be built. Check the digirig website in the future for consumer cable availability. See the digirig forum for a discussion on cables: https://forum.digirig.net/t/cable-for-anytone-at-d578uv-iii-pro-plus/548
 
![wire-diagram](https://github.com/jrobertfisher/AT-D578UV-software-mic/assets/21964794/7933b4fb-e2d3-4578-8ddc-267f380fc3ee)

## Code Configurations
This code is a proof of concept that requires a few tweaks to make it run on your system. You'll need to update the Port in the "port" variable to match your system and digirig configuration. You can also update the callsign with your own. It's likely you will need to update the image paths to match your system as well.

![image](https://github.com/jrobertfisher/AT-D578UV-software-mic/assets/21964794/d3444081-42d8-4716-a24e-62268adf6db2)

Configurable callsign label.

![image](https://github.com/jrobertfisher/AT-D578UV-software-mic/assets/21964794/6c292fbe-8132-4d0b-b27b-0debba85121b)

## CAT Commands

* PTT On = 4101000000000006 or \x41\x01\x00\x00\x00\x00\x00\x06
* PTT Off = 41 00 00 00 00 00 00 06 or \x41\x00\x00\x00\x00\x00\x00\x06
* SetFreq_Data_method= TBD
* SetFreqVfoA_Cmd= TBD
* SetFreqVfoA_param_length= TBD
* SetFreqVfoA_hz_res= TBD
* ReadFreqVfoA_Cmd= TBD
* ReadFreqVfoA_Result_Data_method= TBD
* ReadFreqVfoA_Result_hz_res= TBD
* ReadFreqVfoA_Result_Length= TBD
* ReadFreqVfoA_Result_Freq_Start_Pos= TBD
* ReadFreqVfoA_Result_Freq_Length= TBD

If you happen to know any of these, please contact me.

See **[hex keys](https://github.com/jrobertfisher/AT-D578UV-software-mic/blob/main/hex_keys.xlsx)** for full list of buttons to hex.

**VarAC_cat_commands.ini**

`[Anytone AT-D578UVIII]`

`CmdType=HEX`

`PTTOn=4101000000000006`

`PTTOff=4100000000000006`

## Application Support
* **VarAC by 4Z1AC and team** Native support with modified VarAC_cat_commands.ini. (Set Vara FM to Vox mode)
* **Soundmodem by UZ7HO** CAT.dll with AnyTone AT-D578UV support: http://uz7.ho.ua/cat122.zip
* **Vara FM by EA5HVK** Supported in version 4.2.9 (as of 5/22/23) and later: https://rosmodem.wordpress.com/
* **FLRig by W1HKJ** Researching