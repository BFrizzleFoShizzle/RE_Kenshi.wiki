(This page is for RE_Kenshi 0.2.4 which is currently in prerelease testing - come to the `#community-programs` channel on the Genesis Modding Guild discord for discussion)

Kenshi uses a sound engine called Wwise.  
With RE_Kenshi, it is possible to replace existing sounds as well as add new ones.  
This is done by creating a soundbank (.bnk file) with the sound(s) you want to add/replace.  
Important note: Kenshi appears to require 44.1khz files. For best results, use  44.1khz .wav files.

Download and install Wwise 2014.1.6 here: (offline setup seems to work better)  https://www.audiokinetic.com/downloads/previous/?id=2014.1.6_5318

Open Wwise and create a new project.

![new_project](https://user-images.githubusercontent.com/3278884/172032510-7f6249b9-2f51-4cbe-ab42-63c5355de6ba.png)

Drag your sound file onto the Actor-Mixer Hierarchy Default Work Unit and hit "import".

![import_sound](https://user-images.githubusercontent.com/3278884/172032646-36d60608-fc35-4e84-ace5-78208cefae9a.png)

Next, go to the "events" tab, right click on the Default Work Unit and create a new Empty Event.

![new_event](https://user-images.githubusercontent.com/3278884/172032664-d50440a5-f275-452d-b081-cbb826a49989.png)

Select your newly created event, and make sure it's name is identical to the Kenshi sound event you want to replace/add. In this example, I'm using the "Hover" event, which is triggered by hovering the mouse over the main menu buttons. (tutorial on finding event names coming soon!)

![name_event](https://user-images.githubusercontent.com/3278884/172032771-bf615e64-8607-4b6d-8f47-e6be8ab8f2ae.png)

With the "Event Editor" still open, go back to the Audio tab and drag your sound sample onto the event's action panel.

![add_sound_to_event](https://user-images.githubusercontent.com/3278884/172032823-a9264d90-c001-4ef8-8705-7276cb8e4a6c.png)

Go to the "SoundBanks" tab and right click on Default Work Unit and create a new soundbank.

![new_soundbank](https://user-images.githubusercontent.com/3278884/172032842-2a146425-d0ac-42f3-b829-b080f03bdc1a.png)

Double-click your newly-created soundbank to open the SoundBank Editor

![open_soundbank_editor](https://user-images.githubusercontent.com/3278884/172032859-e663ffe6-69e9-4cf7-91b3-97a6e840d031.png)

Go back to the "Events" tab and drag your event onto your soundbank's hierachy inclusion panel

![add_to_soundbank](https://user-images.githubusercontent.com/3278884/172032861-53d69590-2705-4f9a-b405-5d17b71a41d6.png)

Go back to the "SoundBanks" tab, right-click on your soundbank, and click "Generate Soundbank(s) for current platform".

![generate_soundbank](https://user-images.githubusercontent.com/3278884/172032908-b66364a5-742a-4e6c-8699-41a6f8bd0521.png)

This will generate your .bnk file. The default output location is: `Documents/WwiseProjects/<Project Name>/GeneratedSoundBanks/Windows`  
Copy your soundbank file to your Kenshi mod's directory. Create a file named "RE_Kenshi.json" at the root of your mod's folder.
```
{
	"SoundBanks": [
		"../../$(modroot \"sound_test\")/New_SoundBank.bnk"
	]
}
```
(Proper documentation on the format of this json file is coming, for now, here's an example)

![create_mod_json](https://user-images.githubusercontent.com/3278884/172033133-c77bb23f-48f5-434b-bcd6-3dff5014e634.png)
