## raspi4 test

* sampleUI.lua nil error

	work around is to set showBuildNum=false

* Interface 
	* DesktopWindow
		* needs Device build for Linux
		* Simulator > Build > Linux > ARM is grayed out

	* NativeTextField
		* "LinuxTextBoxObject: SetValueForKey 'placeholder' is not implemented"
		* "LinuxTextBoxObject: SetValueForKey 'isEditable' is not implemented"

	* NativeDisplayObject
		* Activity Button does not show anything
		* MapView is disabled
		* "Warning:Web extension not found"

	* NativeKeyboard
		* "LinuxTextBoxObject: SetValueForKey 'inputType' is not implemented"

* Media
	* Audio 
		* raspi-config > system > audio > ear phone jack

	* Camera 
		* work if attach a camera?

	* New Video 
		* not working in Mac either, download error?

	* PhotoPicker
		* "Can't open the photo library as is not supported on this platform."

	* SimpleAudioRecorder
		* work if a mic is attached?

	* VideoPlayer
		* not working. download error?

	* Async Image Download
		* Segmentation fault      ./Solar2DSimulator

	* Facebook
		* 	"The 'plugin.facebook.v4' library is not available in the Solar2D Simulator."

* Strage
	* ScreenCaptureToFile
		* not find entireScreen.jpg in Documents folder

	* Notification
		*  "trying to download plugin.notifications from https://github.com/coronalabs/com.coronalabs-plugin.notifications/releases/download/v1/2017.3060-win32-sim.tgz"

## jetson nano

* same as raspi4 except New Video and Video Player are working.

> HDMI does not play sound. (TODO) Check the configuration to play audio with Jetson Nano.
