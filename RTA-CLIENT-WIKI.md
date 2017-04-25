Welcome to the WPF_RTA_SERVER_CLIENT wiki!

# WPF_ScreenSharingClientPlayer wiki!

//this is the WPF Version of the previous WinForm Version[WinFormVersion](https://github.com/nafis007/RTA-Screen-Sharing-Player-Client)

CODEC NEEDED IN REFERENCES : MjpegProcessor

# DisplayForm

This is a very simple WPF application. It has an Image box, a text field and a play button.

**private void playSharedScreen() :**

This initializes an MjpegDecoder object. It parses the stream from the URL given in the text field and calls the FrameReady function. 

**private void mjpeg_FrameReady(object sender, FrameReadyEventArgs e) :**

This takes the images from the Image box.

There is a checking for multiple button click on the Play Button. Only a single button click will work. Trying to play for more than once will give an error message. This will occurs of course when a valid URL is given. In case the URL Field is empty, and some one hits the play button, it will show a message box saying to give a valid URL.
<br>

# Running this project/Application :
Firstly, we need to run the server and start streaming. That will give us the server url.

Then we just need to start the solution of this project and paste the server URL(with port number) in the text box and hit the play button.

The Server's Screen should be displayed now.

The Flow Chart is given in the root (WPF_RTA_SERVER_CLIENT) of this repository. 
And, the editable link is this : [RTA_Client_FlowChart_EditableLink](https://creately.com/diagram/j1vzsh412/pL5guDchGdsKuBn55mACt6XO6dU%3D)
