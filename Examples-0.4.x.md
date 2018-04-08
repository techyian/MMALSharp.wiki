# Examples

**The 0.4 release is currently in active development and the examples here are likely to change during the course of the release.**

If you want to change any of the default configuration settings, this can be done by modifying the static properties within the `MMALCameraConfig` class. The main class, `MMALCamera` which interfaces to the rest of the functionality the library provides is a Singleton and is called as follows: `MMALCamera cam = MMALCamera.Instance`.

MMALSharp is asynchronous in nature, preventing any blocking of the main thread in your application. If you are planning on using MMALSharp within a console application, it is important to provide a context which your application will use when returning from asynchronous method calls. In the examples below, we are demonstrating usage with `AsyncContext` included in the `Nito.AsyncEx` library by [@StephenClary](https://github.com/StephenCleary/AsyncEx). GUI applications provide their own context and therefore this should not be necessary.

## Image capture

### Simple JPEG capture

**Helper mode**

```
static void Main(string[] args)
{                        
    MMALCamera cam = MMALCamera.Instance;

    AsyncContext.Run(async () =>
    {                
        using (var imgCaptureHandler = new ImageStreamCaptureHandler("/home/pi/images/", "jpg"))        
        {            
            await cam.TakePicture(imgCaptureHandler, MMALEncoding.JPEG, MMALEncoding.I420);
        }
    });

    cam.Cleanup();
}
```


**Manual mode**

```

static void Main(string[] args)
{                        
    MMALCamera cam = MMALCamera.Instance;

    AsyncContext.Run(async () =>
    {                
        using (var imgCaptureHandler = new ImageStreamCaptureHandler("/home/pi/images/", "jpg"))
        using (var imgEncoder = new MMALImageEncoder(imgCaptureHandler))
        using (var nullSink = new MMALNullSinkComponent())
        {
            cam.ConfigureCameraSettings();
            
            //Create our component pipeline.         
            imgEncoder.ConfigureOutputPort(0, MMALEncoding.JPEG, MMALEncoding.I420, 90);
                    
            cam.Camera.StillPort.ConnectTo(imgEncoder);                    
            cam.Camera.PreviewPort.ConnectTo(nullSink);
            
            //Camera warm up time
            await Task.Delay(2000);        
            await cam.ProcessAsync(cam.Camera.StillPort);
        }

    });

    cam.Cleanup();
}

```

### Raw image capture from camera (no encoder - see RaspiStillYUV). Uses the YUV420 pixel format directly from the camera.

**Helper mode**

```
static void Main(string[] args)
{                        
    MMALCamera cam = MMALCamera.Instance;

    AsyncContext.Run(async () =>
    {                
        using (var imgCaptureHandler = new ImageStreamCaptureHandler("/home/pi/images/", "raw"))        
        {            
            await cam.TakeRawPicture(imgCaptureHandler);
        }
    });

    cam.Cleanup();
}
```

### Timelapse mode

```

static void Main(string[] args)
{                        
    MMALCamera cam = MMALCamera.Instance;

    AsyncContext.Run(async () =>
    {
        //This example will take an image every 10 seconds for 4 hours
        using (var imgCaptureHandler = new ImageStreamCaptureHandler("/home/pi/images/", "jpg"))
        {
            var cts = new CancellationTokenSource(TimeSpan.FromHours(4));
            var tl = new Timelapse { Mode = TimelapseMode.Second, CancellationToken = cts.Token, Value = 10 };
            await cam.TakePictureTimelapse(imgCaptureHandler, MMALEncoding.JPEG, MMALEncoding.I420, tl);
        }
    }); 

    cam.Cleanup();
}

```


### Timeout mode

```

static void Main(string[] args)
{                        
    MMALCamera cam = MMALCamera.Instance;

    AsyncContext.Run(async () =>
    {
        using (var imgCaptureHandler = new ImageStreamCaptureHandler("/home/pi/images/", "jpg"))
        {
            var cts = new CancellationTokenSource(TimeSpan.FromHours(4));
            await cam.TakePictureTimeout(imgCaptureHandler, MMALEncoding.JPEG, MMALEncoding.I420, cts.Token);
        }
    });

    cam.Cleanup();
}

```


### Change encoding type

```
static void Main(string[] args)
{                        
    MMALCamera cam = MMALCamera.Instance;

    AsyncContext.Run(async () =>
    {                
        using (var imgCaptureHandler = new ImageStreamCaptureHandler("/home/pi/images/", "jpg"))
        using (var imgEncoder = new MMALImageEncoder(imgCaptureHandler))
        using (var nullSink = new MMALNullSinkComponent())
        {
            cam.ConfigureCameraSettings();

            //Create our component pipeline.         
            imgEncoder.ConfigureOutputPort(0, MMALEncoding.JPEG, MMALEncoding.I420, 90);
                    
            cam.Camera.StillPort.ConnectTo(imgEncoder);                    
            cam.Camera.PreviewPort.ConnectTo(nullSink);
            
            //Camera warm up time
            await Task.Delay(2000);

            await cam.ProcessAsync(cam.Camera.StillPort);
        }

        using (var imgCaptureHandler = new ImageStreamCaptureHandler("/home/pi/images/", "bmp"))
        using (var imgEncoder = new MMALImageEncoder(imgCaptureHandler))
        using (var nullSink = new MMALNullSinkComponent())
        {
            cam.ConfigureCameraSettings();
            //Create our component pipeline.         
            imgEncoder.ConfigureOutputPort(0, MMALEncoding.BMP, MMALEncoding.RGB32, 90);
                             
            cam.Camera.StillPort.ConnectTo(imgEncoder);                    
            cam.Camera.PreviewPort.ConnectTo(nullSink);
            
            //Camera warm up time
            await Task.Delay(2000);

            await cam.ProcessAsync(cam.Camera.StillPort);
        }

    });

    cam.Cleanup();
}
```


## Video recording

### Simple video recording

**Helper mode**

```
//Self-contained method for recording H.264 video for a specified amount of time. Records at 30fps, 25Mb/s at the highest quality.
static void Main(string[] args)
{                        
    MMALCamera cam = MMALCamera.Instance;

    AsyncContext.Run(async () =>
    {                
        using (var vidCaptureHandler = new VideoStreamCaptureHandler("/home/pi/videos/", "avi"))        
        {    
            var cts = new CancellationTokenSource(TimeSpan.FromMinutes(3));
            //Take video for 3 minutes.
            await cam.TakeVideo(vidCaptureHandler, cts.Token);
        }

    });

    cam.Cleanup();
}
```

**Manual mode**

```

static void Main(string[] args)
{                        
    MMALCamera cam = MMALCamera.Instance;

    AsyncContext.Run(async () =>
    {                
        using (var vidCaptureHandler = new VideoStreamCaptureHandler("/home/pi/videos/", "avi"))
        using (var vidEncoder = new MMALVideoEncoder(vidCaptureHandler))
        using (var renderer = new MMALVideoRenderer())
        {
            cam.ConfigureCameraSettings();

            //Create our component pipeline. Here we are using the H.264 standard with a YUV420 pixel format. The video will be taken at 25mb/s.
            vidEncoder.ConfigureOutputPort(0, MMALEncoding.H264, MMALEncoding.I420, 0, 25000000);

            cam.Camera.VideoPort.ConnectTo(vidEncoder);
            cam.Camera.PreviewPort.ConnectTo(renderer);
                                                  
            //Camera warm up time
            await Task.Delay(2000);
            
            var cts = new CancellationTokenSource(TimeSpan.FromMinutes(3));

            //Take video for 3 minutes.
            await cam.ProcessAsync(cam.Camera.VideoPort, cts.Token);
        }

    });

    cam.Cleanup();
}

```

### Segmented recording mode

```

static void Main(string[] args)
{       
    //Required for segmented recording mode
    MMALCameraConfig.InlineHeaders = true;
                 
    MMALCamera cam = MMALCamera.Instance;

    AsyncContext.Run(async () =>
    {                
        using (var vidCaptureHandler = new VideoStreamCaptureHandler("/home/pi/videos/", "avi"))
        using (var vidEncoder = new MMALVideoEncoder(vidCaptureHandler, null, new Split { Mode = TimelapseMode.Second, Value = 30 }))
        using (var renderer = new MMALVideoRenderer())
        {
            cam.ConfigureCameraSettings();

            //Create our component pipeline. Here we are using the H.264 standard with a YUV420 pixel format. The video will be taken at 25mb/s.
            vidEncoder.ConfigureOutputPort(0, MMALEncoding.H264, MMALEncoding.I420, 0, 25000000);

            cam.Camera.VideoPort.ConnectTo(vidEncoder);
            cam.Camera.PreviewPort.ConnectTo(renderer);
            cam.ConfigureCameraSettings();
       
            //Camera warm up time
            await Task.Delay(2000);

            var cts = new CancellationTokenSource(TimeSpan.FromMinutes(1));

            //Record video for 1 minute, using segmented video record to split into multiple files every 30 seconds.
            await cam.ProcessAsync(cam.Camera.VideoPort, cts.Token);
        }

    });

    cam.Cleanup();
}

```


### Change encoding type

```
static void Main(string[] args)
{                        
    MMALCamera cam = MMALCamera.Instance;

    AsyncContext.Run(async () =>
    {                
        using (var vidCaptureHandler = new VideoStreamCaptureHandler("/home/pi/videos/", "avi"))
        using (var vidEncoder = new MMALVideoEncoder(vidCaptureHandler))
        using (var renderer = new MMALVideoRenderer())
        {
            cam.ConfigureCameraSettings();   

            //Create our component pipeline. Here we are using the H.264 standard with a YUV420 pixel format. The video will be taken at 25mb/s.
            vidEncoder.ConfigureOutputPort(0, MMALEncoding.H264, MMALEncoding.I420, 0, 25000000);

            cam.Camera.VideoPort.ConnectTo(vidEncoder);
            cam.Camera.PreviewPort.ConnectTo(renderer);
            
            //Camera warm up time
            await Task.Delay(2000);                   

            var cts = new CancellationTokenSource(TimeSpan.FromMinutes(3));
                   
            //Take video for 3 minutes.
            await cam.ProcessAsync(cam.Camera.VideoPort, cts.Token);
        }

        using (var vidCaptureHandler = new VideoStreamCaptureHandler("/home/pi/videos/", "mjpeg"))
        using (var vidEncoder = new MMALVideoEncoder(vidCaptureHandler))
        using (var renderer = new MMALVideoRenderer())
        {
            cam.ConfigureCameraSettings();   

            //Create our component pipeline. Here we are using the H.264 standard with a YUV420 pixel format. The video will be taken at 25mb/s at the highest quality setting for MJPEG (90).
            vidEncoder.ConfigureOutputPort(0, MMALEncoding.MJPEG, MMALEncoding.I420, 90, 25000000);

            cam.Camera.VideoPort.ConnectTo(vidEncoder);
            cam.Camera.PreviewPort.ConnectTo(renderer);
                                        
            //Camera warm up time
            await Task.Delay(2000); 

            var cts = new CancellationTokenSource(TimeSpan.FromMinutes(3));
          
            //Take video for 3 minutes.
            await cam.ProcessAsync(cam.Camera.VideoPort, cts.Token);
        }
    });

    cam.Cleanup();
}

```


## FFmpeg specific

For FFmpeg methods, you will need to install the latest version of FFmpeg from source - do not install from the Raspbian repositories as they don't have H.264 support.

**Note: All FFmpeg functionality is provided in the MMALSharp.FFmpeg namespace.**

### RTMP streaming

```

static void Main(string[] args)
{                        
    MMALCamera cam = MMALCamera.Instance;

    AsyncContext.Run(async () =>
    {            
        //An RTMP server needs to be listening on the address specified in the capture handler. I have used the Nginx RTMP module for testing.    
        using (var ffCaptureHandler = FFmpegCaptureHandler.RTMPStreamer("mystream", "rtmp://192.168.1.91:6767/live"))
        using (var vidEncoder = new MMALVideoEncoder(ffCaptureHandler))
        using (var renderer = new MMALVideoRenderer())
        {
            cam.ConfigureCameraSettings(); 

            //Create our component pipeline. Here we are using the H.264 standard with a YUV420 pixel format. The video will be taken at 25mb/s at the highest quality setting (10).
            vidEncoder.ConfigureOutputPort(0, MMALEncoding.H264, MMALEncoding.I420, 0, 25000000);

            cam.Camera.VideoPort.ConnectTo(vidEncoder);
            cam.Camera.PreviewPort.ConnectTo(renderer);
                                    
            //Camera warm up time
            await Task.Delay(2000);

            var cts = new CancellationTokenSource(TimeSpan.FromMinutes(3));
              
            //Take video for 3 minutes.
            await cam.ProcessAsync(cam.Camera.VideoPort, cts.Token);
        }

    });

    cam.Cleanup();
}

```


### Raw video convert

This is a useful capture mode as it will push the elementary H.264 stream into an AVI container which can be opened by media players such as VLC.

```
static void Main(string[] args)
{                        
    MMALCamera cam = MMALCamera.Instance;

    AsyncContext.Run(async () =>
    {        
        using (var ffCaptureHandler = FFmpegCaptureHandler.RawVideoToAvi("/home/pi/videos/", "testing1234"))
        using (var vidEncoder = new MMALVideoEncoder(ffCaptureHandler))
        using (var renderer = new MMALVideoRenderer())
        {
            cam.ConfigureCameraSettings(); 

            vidEncoder.ConfigureOutputPort(0, MMALEncoding.H264, MMALEncoding.I420, 0, 25000000);

            cam.Camera.VideoPort.ConnectTo(vidEncoder);
            cam.Camera.PreviewPort.ConnectTo(renderer);
                              
            //Camera warm up time
            await Task.Delay(2000);

            var cts = new CancellationTokenSource(TimeSpan.FromMinutes(3));
                    
            //Take video for 3 minutes.
            await cam.ProcessAsync(cam.Camera.VideoPort, cts.Token);
        }

    });

    cam.Cleanup();
}

```


### Images to video

This example will push all images processed by an image capture handler into a playable video.

```

static void Main(string[] args)
{                        
    MMALCamera cam = MMALCamera.Instance;
    
    AsyncContext.Run(async () =>
    {
        //This example will take an image every 10 seconds for 4 hours
        using (var imgCaptureHandler = new ImageStreamCaptureHandler("/home/pi/images/", "jpg"))
        {
            var cts = new CancellationTokenSource(TimeSpan.FromHours(4));

            var tl = new Timelapse { Mode = TimelapseMode.Second, CancellationToken = cts.Token, Value = 10 };
            await cam.TakePictureTimelapse(imgCaptureHandler, MMALEncoding.JPEG, MMALEncoding.I420, tl);

            //Process all images captured into a video at 2fps.
            imgCaptureHandler.ImagesToVideo("/home/pi/images/", 2);
        }
    }); 

    cam.Cleanup();
}

```

## Resizer Component

The `MMALResizerComponent` can be connected to your pipeline to change the width/height and encoding type/pixel format of frames captured by the camera component. The resizer component itself is an `MMALDownstreamHandlerComponent` meaning you can process data to a file directly from it without the need to connect an encoder. 

```
static void Main(string[] args)
{                        
    MMALCamera cam = MMALCamera.Instance;

    AsyncContext.Run(async () =>
    {                
        using (var imgCaptureHandler = new ImageStreamCaptureHandler("/home/pi/images/", "jpg"))
        using (var resizer = new MMALResizerComponent(800, 600, null))
        using (var imgEncoder = new MMALImageEncoder(imgCaptureHandler))
        using (var nullSink = new MMALNullSinkComponent())
        {
            cam.ConfigureCameraSettings();

            //Create our component pipeline.         
            resizer.ConfigureInputPort(MMALEncoding.OPAQUE, MMALEncoding.I420, cam.Camera.StillPort);
            resizer.ConfigureOutputPort(0, MMALEncoding.I420, MMALEncoding.I420, 0);
            
            imgEncoder.ConfigureOutputPort(0, MMALEncoding.JPEG, MMALEncoding.I420, 90);
                    
            cam.Camera.StillPort.ConnectTo(resizer);                    
            resizer.Outputs[0].ConnectTo(imgEncoder);
            cam.Camera.PreviewPort.ConnectTo(nullSink);
                              
            //Camera warm up time
            await Task.Delay(2000);
  
            await cam.ProcessAsync(cam.Camera.StillPort);
        }

    });

    cam.Cleanup();
}
```

## Splitter Component

The `MMALSplitterComponent` connects exclusively to the video port of the camera component. From here, the splitter provides 4 output ports, allowing you to further extend your pipeline and produce up to 4 file outputs at any given time. 

```
static void Main(string[] args)
{                        
    MMALCamera cam = MMALCamera.Instance;

    AsyncContext.Run(async () =>
    {
        using (var handler = new VideoStreamCaptureHandler("/home/pi/video/", "avi"))
        using (var handler2 = new VideoStreamCaptureHandler("/home/pi/video/", "avi"))
        using (var handler3 = new VideoStreamCaptureHandler("/home/pi/video/", "avi"))
        using (var handler4 = new VideoStreamCaptureHandler("/home/pi/video/", "avi"))
        using (var splitter = new MMALSplitterComponent(null))
        using (var vidEncoder = new MMALVideoEncoder(handler, DateTime.Now.AddSeconds(10)))
        using (var vidEncoder2 = new MMALVideoEncoder(handler2, DateTime.Now.AddSeconds(15)))
        using (var vidEncoder3 = new MMALVideoEncoder(handler3, DateTime.Now.AddSeconds(10)))
        using (var vidEncoder4 = new MMALVideoEncoder(handler4, DateTime.Now.AddSeconds(10)))
        using (var renderer = new MMALVideoRenderer())
        {
            cam.ConfigureCameraSettings();

            //Create our component pipeline.         
            splitter.ConfigureInputPort(MMALEncoding.I420, MMALEncoding.I420, PiCamera.Cam.Camera.VideoPort);
            splitter.ConfigureOutputPort(0, MMALEncoding.OPAQUE, MMALEncoding.I420, 0);
            splitter.ConfigureOutputPort(1, MMALEncoding.OPAQUE, MMALEncoding.I420, 0);
            splitter.ConfigureOutputPort(2, MMALEncoding.OPAQUE, MMALEncoding.I420, 0);
            splitter.ConfigureOutputPort(3, MMALEncoding.OPAQUE, MMALEncoding.I420, 0);

            vidEncoder.ConfigureInputPort(MMALEncoding.OPAQUE, MMALEncoding.I420, splitter.Outputs[0]);
            vidEncoder.ConfigureOutputPort(0, MMALEncoding.H264, MMALEncoding.I420, 10, 25000000);

            vidEncoder2.ConfigureInputPort(MMALEncoding.OPAQUE, MMALEncoding.I420, splitter.Outputs[1]);
            vidEncoder2.ConfigureOutputPort(0, MMALEncoding.H264, MMALEncoding.I420, 20, 25000000);
            vidEncoder3.ConfigureInputPort(MMALEncoding.OPAQUE, MMALEncoding.I420, splitter.Outputs[2]);
            vidEncoder3.ConfigureOutputPort(0, MMALEncoding.H264, MMALEncoding.I420, 30, 25000000);

            vidEncoder4.ConfigureInputPort(MMALEncoding.OPAQUE, MMALEncoding.I420, splitter.Outputs[3]);
            vidEncoder4.ConfigureOutputPort(0, MMALEncoding.H264, MMALEncoding.I420, 40, 25000000);

            cam.Camera.VideoPort.ConnectTo(splitter);

            splitter.Outputs[0].ConnectTo(vidEncoder);
            splitter.Outputs[1].ConnectTo(vidEncoder2);
            splitter.Outputs[2].ConnectTo(vidEncoder3);
            splitter.Outputs[3].ConnectTo(vidEncoder4);

            cam.Camera.PreviewPort.ConnectTo(renderer);

            //Camera warm up time
            await Task.Delay(2000);

            await cam.ProcessAsync(cam.Camera.VideoPort);
        }

    });

    cam.Cleanup();
}
```

## Quantization parameter

The quantization parameter allows us to set a variable bitrate when recording in H.264 encoding. To enable this behavior, set the bitrate parameter to '0' and set the quality parameter to a value between 1-10. **Note:** this only applies to H.264, MJPEG makes use of both the quality **and** bitrate values.

```

static void Main(string[] args)
{                        
    MMALCamera cam = MMALCamera.Instance;

    AsyncContext.Run(async () =>
    {                
        using (var vidCaptureHandler = new VideoStreamCaptureHandler("/home/pi/videos/", "avi"))
        using (var vidEncoder = new MMALVideoEncoder(vidCaptureHandler))
        using (var renderer = new MMALVideoRenderer())
        {
            cam.ConfigureCameraSettings();

            //Create our component pipeline. Here we are using the H.264 standard with a YUV420 pixel format. We make use of the quantization parameter (quality) to set a variable bitrate. The value 10 is the highest setting.
            vidEncoder.ConfigureOutputPort(0, MMALEncoding.H264, MMALEncoding.I420, 10);

            cam.Camera.VideoPort.ConnectTo(vidEncoder);
            cam.Camera.PreviewPort.ConnectTo(renderer);
                       
            //Camera warm up time
            await Task.Delay(2000);                 

            var cts = new CancellationTokenSource(TimeSpan.FromMinutes(3));
                     
            //Take video for 3 minutes.
            await cam.ProcessAsync(cam.Camera.VideoPort, cts.Token);
        }

    });

    cam.Cleanup();
}

```

## Print pipeline

Version 0.3 brings the ability to print out the current component pipeline you have configured - this can be useful when using many components and encoders (such as the splitter). 

Calling the `PrintPipeline()` method on the `MMALCamera` instance will print your current pipeline to the console window.

```

static void Main(string[] args)
{                        
    MMALCamera cam = MMALCamera.Instance;

    AsyncContext.Run(async () =>
    {                
        using (var imgCaptureHandler = new ImageStreamCaptureHandler("/home/pi/images/", "jpg"))
        using (var imgEncoder = new MMALImageEncoder(imgCaptureHandler))
        using (var nullSink = new MMALNullSinkComponent())
        {
            cam.ConfigureCameraSettings();

            //Create our component pipeline.         
            imgEncoder.ConfigureOutputPort(0, MMALEncoding.JPEG, MMALEncoding.I420, 90);
                    
            cam.Camera.StillPort.ConnectTo(imgEncoder);                    
            cam.Camera.PreviewPort.ConnectTo(nullSink);
            
            cam.PrintPipeline();

            //Camera warm up time
            await Task.Delay(2000);  
                    
            await cam.ProcessAsync(cam.Camera.StillPort);
        }

    });

    cam.Cleanup();
}

```

## Encode/Decode from FileStream


### Image encode/decode

MMALSharp provides the ability to encode/decode images fed from FileStreams. It supports GIF, BMP, JPEG and PNG file formats, and decoding must be carried out to the following:

+ JPEG -> YUV420/422
+ GIF -> RGB565
+ BMP/PNG -> RGBA

**Encode**

```

static void Main(string[] args)
{                        
    MMALCamera cam = MMALCamera.Instance;

    AsyncContext.Run(async () =>
    {                                
        using (var stream = File.OpenRead("/home/pi/raw_jpeg_decode.raw"))
        using (var imgCaptureHandler = new TransformStreamCaptureHandler(stream, "/home/pi/images/", "raw"))                
        using (var imgEncoder = new MMALImageFileEncoder(imgCaptureHandler))
        {
            //Create our component pipeline.
            imgEncoder.ConfigureInputPort(MMALEncoding.I420, null, 2592, 1944);
            imgEncoder.ConfigureOutputPort(MMALEncoding.BMP, MMALEncoding.I420, 90, zeroCopy: true);
    
            await imgEncoder.Convert();
            Console.WriteLine("Finished");
        }
    });

    cam.Cleanup();
}

```

**Decode**

```

static void Main(string[] args)
{                        
    MMALCamera cam = MMALCamera.Instance;

    AsyncContext.Run(async () =>
    {                                
        using (var stream = File.OpenRead("/home/pi/test.jpg"))
        using (var imgCaptureHandler = new TransformStreamCaptureHandler(stream, "/home/pi/images/", "raw"))                
        using (var imgDecoder = new MMALImageFileDecoder(imgCaptureHandler))
        {
            //Create our component pipeline.
            imgDecoder.ConfigureInputPort(MMALEncoding.JPEG, null);
            imgDecoder.ConfigureOutputPort(MMALEncoding.I420, null, 90, zeroCopy: true);
    
            await imgDecoder.Convert();
            Console.WriteLine("Finished");
        }
    });

    cam.Cleanup();
}

```
