Welcome to the WPF_RtaStreamer wiki!

Protocol Used                      : RTA

CODEC NEEDED IN REFERENCES         : MJPEG Processor


<br>
We have two projects here : 

1. rtaNetworking.Streaming

2. rtaVideoStreamer

rtaNetworking.Streaming is basically used as a library for rtaVideoStreamer.

<br>

# rtaVideoStreamer


# MainWindow.xaml.cs : 
This is where the main window components are initialized and other functions are used to handle UI issues. 



**public void initializeTimer()** initializes necessary things for using DispatcherTimer. This is used for counting the current connected clients on the server.

**private string getServerIpAndPortURL(ImageStreamingServer server)** : The code snippet is given below : 

Here we try to receive the ip address of the server by host name. But there can be multiple ips on the same pc, like if an emulator is installed on that. To handle this issue, we always get the last ip address from the address list, since it gives the actual ip which the server is using to stream the shared screen.

The ImageStreamingServer is passed in this function to get the server port number which is in the library : rtaNetworking.Streaming.

It returns a string which is like an url with "http://" added in the beginning and the rest is the IP:Port. Because the client url field only accepts this format.

```` 
       private string getServerIpAndPortURL(ImageStreamingServer server)
       {
            string hostName = Dns.GetHostName(); // Retrive the Name of HOST

            int lastIpAddressIndex = Dns.GetHostByName(hostName).AddressList.Length - 1; //always get the last ip for streaming

            //System.Diagnostics.Debug.WriteLine("Checking last ip index : " + lastIpAddressIndex);

            string myIP = Dns.GetHostByName(hostName).AddressList[lastIpAddressIndex].ToString();

            string myPORT = server.getPortNumber().ToString();

            string ipAndPortURL = "http://" + myIP + ":" + myPORT;  //made like an url 
                                                                //since the client player only accepts this format

            return ipAndPortURL;
       }

````

<br>

**private int getAvailablePort(int port)** : In the _Server.Start(int port) we need to give the server a valid port. But if we just hard coded it, the same port could have been being used for some other server in the same machine, before our this server started. That would result in a port collision. To avoid that, we use this function. It takes the port number, checks if it is free. If free, it just returns it. If not, it tries another port by adding 2 to it and keeps this process going until it does not collide with any other server. The code snippet is given below:

````
        private int getAvailablePort(int port)
        {
            Boolean isAvailable = false;  //just for debugging

            IPGlobalProperties ipGlobalProperties = IPGlobalProperties.GetIPGlobalProperties();
    

            IPEndPoint[] objEndPoints = ipGlobalProperties.GetActiveTcpListeners();

            foreach (IPEndPoint endPoint in objEndPoints)
            {
                System.Diagnostics.Debug.WriteLine("Checking bug : " + endPoint.Port);
                if (endPoint.Port == port)
                {
                    isAvailable = false;
                    port += 2;
                }
                else
                {
                    isAvailable = true;
                    
                }
            }

            System.Diagnostics.Debug.WriteLine("Checking port avaialability : " + isAvailable + " " + port);
            return port;
        }
````
<br>

**private void dispatcherTimer_Tick(object sender, EventArgs e)** : This gets the count of the client and shows it on
ClientCount Text Block. it also checks whether the server is null or not so it does not face any exception. 

**private void StartButton_Click(object sender, RoutedEventArgs e)** : It starts the serve. But also checks if the server is running or not. If running, hitting start button will show an error message box, prohibiting multiple server run.

# rtaNetworking.Streaming

# ImageStreamingServer.cs : 
**Screen.Snapshots(480,true)** is used to set the resolution and showing the cursor. It Uses an overloaded function Snapshots from the static class Screen which is a little below on this cs file. This SnapShots(int height, bool showCursor) function just takes the resolution requirement as height ( 480 is more like 480p ). We calculate the width inside, using the server screen display ratio. Then we use this dimensions for destination image.

The Interval is the delay (in ms) between each images to send. So frame rate is basically = 1000ms / Interval.
For now we are keeping this at 15fps.

The Start() and Stop() functions are used for thread starting and stopping.

**private void ServerThread(object state)** is the main thread of the server that serves all the new connections from clients.

**private void ClientThread(object client) :**  Each client connection will be served by this thread. This is where we actually use the MjpegWriter object to write images as MJPEG from the ImageSource. We shall go the MjpegWriter very soon.

**Screen** static class deals with all the viewing functions and returning the images. 

**public int getPortNumber()** is used to return myPort which is an instance variable of this class. this myPort gets it's value in **private void ServerThread(object state)** where (int)state is assigned to myPort. This getPortNumber() function is used in MainWindow.xaml.cs to attach it with the url.

<br>

# MjpegWriter.cs : 

Provides a stream writer that can be used to write images as MJPEG or (Motion JPEG) to any stream.

There are several overloaded write functions here, which are given below : 

````
        public void Write(Image image)
        {
            MemoryStream ms = BytesOf(image);
            this.Write(ms);
        }

        public void Write(MemoryStream imageStream)
        {

            StringBuilder sb = new StringBuilder();

            sb.AppendLine();
            sb.AppendLine(this.Boundary);
            sb.AppendLine("Content-Type: image/jpeg");
            sb.AppendLine("Content-Length: " + imageStream.Length.ToString());
            sb.AppendLine();
            System.Diagnostics.Debug.WriteLine("image stream size : " + imageStream.Length.ToString());
            Write(sb.ToString());
            imageStream.WriteTo(this.Stream);
            Write("\r\n");
            
            this.Stream.Flush();

        }

        private void Write(byte[] data)
        {
            this.Stream.Write(data, 0, data.Length);
        }

        private void Write(string text)
        {
            byte[] data = BytesOf(text);
            this.Stream.Write(data, 0, data.Length);
        }
````

<br>

# Running the project/ Application : 

First, We have to run the solution of this project.

Secondly, We hit the Start Streaming Button. Then we get an url in the text field below and client count shows 0 since no one is connected yet.

After that; pasting the server URL in any browser or client-player-textfield, and hitting enter or play button, we can see the server's screen. The client count will increase/decrease accordingly.

The Flow Charts (PART1 & PART2) are given in the root (WPF_RTA_SERVER_CLIENT) of this repository. And, the editable links are : 

PART1 : [RTA_SERVER_FlowChart_PART1_EditableLink](https://creately.com/diagram/j1xfnr831/gAiNtly6dvZfAndt5xDpnNT7Fc%3D)

PART2 : [RTA_SERVER_FlowChart_PART2_EditableLink](https://creately.com/diagram/j1xgbqeg1/iF80adCyYH2DHYFwtmlrqUgNjA%3D)
