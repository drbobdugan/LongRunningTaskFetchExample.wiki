## LongRunningTaskFetchExample

A minimized project that demonstrates how use the long running task background fetch.  The project has two major pieces:
- a python webserver program run on a host accessible to your iOS device
- an xcode project that will be deployed and run on your iOS device

The webserver program `fetchserver.py` should be run on a machine accessible to your iOS device.  The program will accept upload requests from your iOS device.  **NOTE:** You must edit the postserver.py program and modify the `SERVERID` and `PORT` variables to configure them for the machine you are running the program on.  DO NOT USE `localhost` or `127.0.0.1` as the `SERVERID` instead use the name of the machine (e.g. `bowsprit`) or the IP address of the machine (e.g. `10.157.239.129`).  A run of the program looks like this (after receiving an upload request from your iOS device):

    Tue Nov 17 10:54:44 2015 Server STARTS with id: bowsprit port: 42000.  Use <ctrl-c> to stop.
    GET request received headers:
    Host: 10.157.239.129:42000
    Connection: keep-alive
    Accept-Encoding: gzip, deflate
    User-Agent: LongRunningTaskFetchExample/1 CFNetwork/711.5.6 Darwin/14.0.0
    Accept-Language: en-us
    Accept: */*

    10.157.239.121 - - [17/Nov/2015 10:59:57] "GET / HTTP/1.1" 200 -

The xcode project should be imported into xcode and can be run from xcode (lots of good debugging feedback) or standalone after deployed to an iOS device. After downloading, building, deploying, and running the project you will see a simple UI:

<img src="http://www.stonehill.edu/compsci/bdugan/LongRunningTaskFetchExample/Screenshot.png" height=500/>

- `State`: Ready, Fetching
- `Time(s)`: time elapsed since background fetch began
- `URL`: enter the domain name or IP address of the web server you will upload the file to
- `Data`: the server response from the fetch request

To start the long running task background fetch use the xcode `Debug -> Simulate Background Fetch`.  This will put the application in the background and invoke `UIApplicationDelegate -> application:performFetchWithCompletionHandler:` which will start the background fetch.  

**NOTE:** do not put the application in the background manually (e.g. via the home button on the iOS device).  If you do this then the xcode `Debug -> Simulate Background Fetch` will not work.

To get feedback about the background fetch you can use a network proxy via OSX terminal window command `rvictl -s [your ios device UDID]` and Wireshark (on network device rvi0) to watch network traffic you can see the data task upload is occurring.  Tell Wireshark to filter only traffic between the phone, the ip address of the server you are uploading the document to, and the port the server is listening on:
<img src="http://www.stonehill.edu/compsci/bdugan/LongRunningTaskFetchExample/Wireshark.png" height=500/>

When you see the HTTP Response (200) and fin,ack (from the background fetch task running on the ios device) appear in the Wireshark capture the background fetch task is complete.

After `UIApplicationDelegate -> application:performFetchWithCompletionHandler:` completes and the background fetch task completes the following methods are called (in this order):
- `NSURLSessionDataDelegate -> URLSession:dataTask:didReceiveResponse:completionHandler:`
- `NSURLSessionDataDelegate -> URLSession:dataTask:didReceiveData:`
- `NSURLSessionTaskDelegate -> URLSession:task:didCompleteWithError:`

The user interface is updated with a new status and a string version of the response from the server.

<img src="http://www.stonehill.edu/compsci/bdugan/LongRunningTaskFetchExample/ScreenshotII.png" height=500/>

Additionally output from the console during the execution of the app looks like this:

    2015-11-17 11:13:27.204 LongRunningTaskFetchExample[206:6560] -[AppDelegate application:didFinishLaunchingWithOptions:]
    2015-11-17 11:13:27.271 LongRunningTaskFetchExample[206:6560] -[AppDelegate applicationDidBecomeActive:]
    2015-11-17 11:13:34.730 LongRunningTaskFetchExample[206:6560] -[AppDelegate applicationWillResignActive:]
    2015-11-17 11:13:34.735 LongRunningTaskFetchExample[206:6560] -[AppDelegate applicationDidEnterBackground:]
    2015-11-17 11:13:35.774 LongRunningTaskFetchExample[206:6560] -[AppDelegate application:performFetchWithCompletionHandler:] begin fetch
    2015-11-17 11:13:35.779 LongRunningTaskFetchExample[206:6560] State: Background, BackgroundTimeRemaining: 28.954397
    2015-11-17 11:13:35.798 LongRunningTaskFetchExample[206:6560] State: Background, BackgroundTimeRemaining: 28.942942
    2015-11-17 11:13:35.799 LongRunningTaskFetchExample[206:6560] -[AppDelegate application:performFetchWithCompletionHandler:] end fetch
    2015-11-17 11:13:36.273 LongRunningTaskFetchExample[206:6690] -[AppDelegate URLSession:dataTask:didReceiveResponse:completionHandler:]: <NSHTTPURLResponse: 0x165c7870> { URL: http://10.157.239.129:42000/ } { status code: 200, headers {
    "Content-Length" = 101;
    "Content-Type" = "text/html";
    Date = "Tue, 17 Nov 2015 16:13:36 GMT";
    Server = "BaseHTTP/0.3 Python/2.7.10";
    } }
    2015-11-17 11:13:36.277 LongRunningTaskFetchExample[206:6690] -[AppDelegate URLSession:dataTask:didReceiveData:]: <html><head><title>GET RESPONSE</title></head><body><p>The fetch data was uploaded.</p></body></html>
    2015-11-17 11:13:36.279 LongRunningTaskFetchExample[206:6690] State: Background, BackgroundTimeRemaining: 28.453642
    2015-11-17 11:13:36.286 LongRunningTaskFetchExample[206:6690] -[AppDelegate URLSession:task:didCompleteWithError:] succeeded with response: <NSHTTPURLResponse: 0x165c7870> { URL: http://10.157.239.129:42000/ } { status code: 200, headers {
    "Content-Length" = 101;
    "Content-Type" = "text/html";
    Date = "Tue, 17 Nov 2015 16:13:36 GMT";
    Server = "BaseHTTP/0.3 Python/2.7.10";
    } }

Results of experimentation show that your iOS app has **30 seconds** from the moment `UIApplicationDelegate -> application:performFetchWithCompletionHandler:` is invoked to complete the fetch and process the response from the server.