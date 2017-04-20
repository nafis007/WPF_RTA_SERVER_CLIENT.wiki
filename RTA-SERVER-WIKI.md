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
            //TcpConnectionInformation[] tcpConnInfoArray = ipGlobalProperties.GetActiveTcpConnections();  //not needed anymore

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
# rtaNetworking.Streaming

# ImageStreamingServer.cs : 
**Screen.Snapshots(640,480,true)** is used to set the resolution and showing the cursor. It Uses an overloaded function Snapshots from the static class Screen which is a little below on this cs file.

The Interval is the delay (in ms) between each images to send. So frame rate is basically = 1000ms / Interval.
For now we are keeping this at 15fps.

The Start() and Stop() functions are used for thread starting and stopping.

**private void ServerThread(object state)** is the main thread of the server that serves all the new connections from clients.

**private void ClientThread(object client) :**  Each client connection will be served by this thread. This is where we actually use the MjpegWriter object to write images as MJPEG from the ImageSource. We shall go the MjpegWriter very soon.

**Screen** static class deals with all the viewing functions and returning the images. 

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

# Running the project

First, we need to manually run the red5 server. It is just running the batch file in the red5-server directory.

Secondly, We have to run the solution of this project.

After that; pasting the server URL in any browser or client-player-textfield, and hitting enter or play button, we can see the server's screen.



