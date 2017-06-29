# Examples

**Note: 0.3 is still in active development and therefore the examples shown here may change during the course of the release.**

If you want to change any of the default configuration settings, this can be done by modifying the static properties within the `MMALCameraConfig` class. The main class, `MMALCamera` which interfaces to the rest of the functionality the library provides is a Singleton and is called as follows: `MMALCamera cam = MMALCamera.Instance`.

MMALSharp is asynchronous in nature, preventing any blocking of the main thread in your application. If you are planning on using MMALSharp within a console application, it is important to provide a context which your application will use when returning from asynchronous method calls. In the examples below, we are demonstrating usage with `AsyncContext` included in the `Nito.AsyncEx` library by [@StephenClary](https://github.com/StephenCleary/AsyncEx). GUI applications provide their own context and therefore this should not be necessary.

## Image capture

### Simple JPEG capture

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
            //Create our component pipeline.         
            imgEncoder.ConfigureOutputPort(0, MMALEncoding.MMAL_ENCODING_JPEG, MMALEncoding.MMAL_ENCODING_I420, 90);
                    
            cam.Camera.StillPort.ConnectTo(imgEncoder);                    
            cam.Camera.PreviewPort.ConnectTo(nullSink);
            cam.ConfigureCameraSettings();
                    
            await this.Cam.BeginProcessing(this.Cam.Camera.StillPort, imgEncoder);
        }

    });

    cam.Cleanup();
}

```

### Timelapse mode

Note: For the 0.3 release, Timelapse and Contiunal stills capture helpers have been removed and should now be constructed manually by the end user.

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
            //Create our component pipeline.         
            imgEncoder.ConfigureOutputPort(0, MMALEncoding.MMAL_ENCODING_JPEG, MMALEncoding.MMAL_ENCODING_I420, 90);
                    
            cam.Camera.StillPort.ConnectTo(imgEncoder);                    
            cam.Camera.PreviewPort.ConnectTo(nullSink);
            cam.ConfigureCameraSettings();
            
            //Take images every 500ms for 20 seconds
            var tl = new Timelapse { Mode = TimelapseMode.Millisecond, Timeout = DateTime.Now.AddSeconds(20), Value = 500 };
            int interval = tl.Value;
            while (DateTime.Now.CompareTo(tl.Timeout) < 0)
	    {                
                await cam.BeginProcessing(cam.Camera.StillPort, imgEncoder);
                await Task.Delay(interval);
            }

            //Take images every 5 seconds for 1 minute
            tl = new Timelapse { Mode = TimelapseMode.Second, Timeout = DateTime.Now.AddMinutes(1), Value = 5 };
            interval = tl.Value * 1000;
            while (DateTime.Now.CompareTo(tl.Timeout) < 0)
	    {                
                await cam.BeginProcessing(cam.Camera.StillPort, imgEncoder);
                await Task.Delay(interval);
            }            
      
            //Take images every 1 minute for 5 minutes.
            var tl = new Timelapse { Mode = TimelapseMode.Minute, Timeout = DateTime.Now.AddMinutes(5), Value = 1 };
            interval = (tl.Value * 60) * 1000;
            while (DateTime.Now.CompareTo(tl.Timeout) < 0)
	    {                
                await cam.BeginProcessing(cam.Camera.StillPort, imgEncoder);
                await Task.Delay(interval);
            }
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
        using (var imgEncoder = new MMALImageEncoder(imgCaptureHandler))
        using (var nullSink = new MMALNullSinkComponent())
        {
            //Create our component pipeline.         
            imgEncoder.ConfigureOutputPort(0, MMALEncoding.MMAL_ENCODING_JPEG, MMALEncoding.MMAL_ENCODING_I420, 90);
                    
            cam.Camera.StillPort.ConnectTo(imgEncoder);                    
            cam.Camera.PreviewPort.ConnectTo(nullSink);
            cam.ConfigureCameraSettings();
            
            //Enabling burst capture mode will increase the speed in which stills are captured
            //cam.Camera.StillPort.SetParameter(MMALParametersCamera.MMAL_PARAMETER_CAMERA_BURST_CAPTURE, true);
        
            //Take images continually for the next 3 minutes.
            DateTime timeout = DateTime.Now.AddMinutes(3);
            while (DateTime.Now.CompareTo(timeout) < 0)
            {
                await cam.BeginProcessing(cam.Camera.StillPort, imgEncoder);
            }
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
            //Create our component pipeline.         
            imgEncoder.ConfigureOutputPort(0, MMALEncoding.MMAL_ENCODING_JPEG, MMALEncoding.MMAL_ENCODING_I420, 90);
                    
            cam.Camera.StillPort.ConnectTo(imgEncoder);                    
            cam.Camera.PreviewPort.ConnectTo(nullSink);
            cam.ConfigureCameraSettings();

            await cam.BeginProcessing(cam.Camera.StillPort, imgEncoder);
        }

        using (var imgCaptureHandler = new ImageStreamCaptureHandler("/home/pi/images/", "bmp"))
        using (var imgEncoder = new MMALImageEncoder(imgCaptureHandler))
        using (var nullSink = new MMALNullSinkComponent())
        {
            //Create our component pipeline.         
            imgEncoder.ConfigureOutputPort(0, MMALEncoding.MMAL_ENCODING_BMP, MMALEncoding.MMAL_ENCODING_RGB32, 90);
                             
            cam.Camera.StillPort.ConnectTo(imgEncoder);                    
            cam.Camera.PreviewPort.ConnectTo(nullSink);
            cam.ConfigureCameraSettings();

            await cam.BeginProcessing(cam.Camera.StillPort, imgEncoder);
        }

    });

    cam.Cleanup();
}
```


## Video recording

### Simple video recording

```

static void Main(string[] args)
{                        
    MMALCamera cam = MMALCamera.Instance;

    AsyncContext.Run(async () =>
    {                
        using (var vidCaptureHandler = new VideoStreamCaptureHandler("/home/pi/videos/", "avi"))
        using (var vidEncoder = new MMALVideoEncoder(vidCaptureHandler, new MMAL_RATIONAL_T(25, 1), DateTime.Now.AddMinutes(3)))
        using (var renderer = new MMALVideoRenderer())
        {
            //Create our component pipeline. Here we are using the H.264 standard with a YUV420 pixel format. The video will be taken at 25mb/s at the highest quality setting (10).
            vidEncoder.ConfigureOutputPort(0, MMALEncoding.MMAL_ENCODING_H264, MMALEncoding.MMAL_ENCODING_I420, 10, 25000000);

            cam.Camera.VideoPort.ConnectTo(vidEncoder);
            cam.Camera.PreviewPort.ConnectTo(renderer);
            cam.ConfigureCameraSettings();
                                      
            //Take video for 3 minutes.
            await cam.BeginProcessing(cam.Camera.VideoPort, vidEncoder);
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
        using (var vidEncoder = new MMALVideoEncoder(vidCaptureHandler, new MMAL_RATIONAL_T(25, 1), DateTime.Now.AddMinutes(1), new Split { Mode = TimelapseMode.Second, Value = 30 }))
        using (var renderer = new MMALVideoRenderer())
        {
            //Create our component pipeline. Here we are using the H.264 standard with a YUV420 pixel format. The video will be taken at 25mb/s at the highest quality setting (10).
            vidEncoder.ConfigureOutputPort(0, MMALEncoding.MMAL_ENCODING_H264, MMALEncoding.MMAL_ENCODING_I420, 10, 25000000);

            cam.Camera.VideoPort.ConnectTo(vidEncoder);
            cam.Camera.PreviewPort.ConnectTo(renderer);
            cam.ConfigureCameraSettings();                               
       
            //Record video for 1 minute, using segmented video record to split into multiple files every 30 seconds.
            await cam.BeginProcessing(cam.Camera.VideoPort, vidEncoder);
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
        using (var vidEncoder = new MMALVideoEncoder(vidCaptureHandler, new MMAL_RATIONAL_T(25, 1), DateTime.Now.AddMinutes(3)))
        using (var renderer = new MMALVideoRenderer())
        {
            //Create our component pipeline. Here we are using the H.264 standard with a YUV420 pixel format. The video will be taken at 25mb/s at the highest quality setting (10).
            vidEncoder.ConfigureOutputPort(0, MMALEncoding.MMAL_ENCODING_H264, MMALEncoding.MMAL_ENCODING_I420, 10, 25000000);

            cam.Camera.VideoPort.ConnectTo(vidEncoder);
            cam.Camera.PreviewPort.ConnectTo(renderer);
            cam.ConfigureCameraSettings();   
                                      
            //Take video for 3 minutes.
            await cam.BeginProcessing(cam.Camera.VideoPort, vidEncoder);
        }

        using (var vidCaptureHandler = new VideoStreamCaptureHandler("/home/pi/videos/", "mjpeg"))
        using (var vidEncoder = new MMALVideoEncoder(vidCaptureHandler, new MMAL_RATIONAL_T(25, 1), DateTime.Now.AddMinutes(3)))
        using (var renderer = new MMALVideoRenderer())
        {
            //Create our component pipeline. Here we are using the H.264 standard with a YUV420 pixel format. The video will be taken at 25mb/s at the highest quality setting for MJPEG (90).
            vidEncoder.ConfigureOutputPort(0, MMALEncoding.MMAL_ENCODING_MJPEG, MMALEncoding.MMAL_ENCODING_I420, 90, 25000000);

            cam.Camera.VideoPort.ConnectTo(vidEncoder);
            cam.Camera.PreviewPort.ConnectTo(renderer);
            cam.ConfigureCameraSettings();   
                                      
            //Take video for 3 minutes.
            await cam.BeginProcessing(cam.Camera.VideoPort, vidEncoder);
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
        using (var vidEncoder = new MMALVideoEncoder(ffCaptureHandler, new MMAL_RATIONAL_T(25, 1), DateTime.Now.AddMinutes(3)))
        using (var renderer = new MMALVideoRenderer())
        {
            //Create our component pipeline. Here we are using the H.264 standard with a YUV420 pixel format. The video will be taken at 25mb/s at the highest quality setting (10).
            vidEncoder.ConfigureOutputPort(0, MMALEncoding.MMAL_ENCODING_H264, MMALEncoding.MMAL_ENCODING_I420, 10, 25000000);

            cam.Camera.VideoPort.ConnectTo(vidEncoder);
            cam.Camera.PreviewPort.ConnectTo(renderer);
            cam.ConfigureCameraSettings(); 
                                      
            //Take video for 3 minutes.
            await cam.BeginProcessing(cam.Camera.VideoPort, vidEncoder);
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
        using (var vidEncoder = new MMALVideoEncoder(ffCaptureHandler, new MMAL_RATIONAL_T(25, 1), DateTime.Now.AddMinutes(3)))
        using (var renderer = new MMALVideoRenderer())
        {
            vidEncoder.ConfigureOutputPort(0, MMALEncoding.MMAL_ENCODING_H264, MMALEncoding.MMAL_ENCODING_I420, 10, 25000000);

            cam.Camera.VideoPort.ConnectTo(vidEncoder);
            cam.Camera.PreviewPort.ConnectTo(renderer);
            cam.ConfigureCameraSettings(); 
                                      
            //Take video for 3 minutes.
            await cam.BeginProcessing(cam.Camera.VideoPort, vidEncoder);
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
        using (var imgCaptureHandler = new ImageStreamCaptureHandler("/home/pi/images/", "jpg"))
        using (var imgEncoder = new MMALImageEncoder(imgCaptureHandler))
        using (var nullSink = new MMALNullSinkComponent())
        {
            //Create our component pipeline.         
            imgEncoder.ConfigureOutputPort(0, MMALEncoding.MMAL_ENCODING_JPEG, MMALEncoding.MMAL_ENCODING_I420, 90);
                    
            cam.Camera.StillPort.ConnectTo(imgEncoder);                    
            cam.Camera.PreviewPort.ConnectTo(nullSink);
            cam.ConfigureCameraSettings(); 

            //Take images every 5 seconds for 1 minute
            var tl = new Timelapse { Mode = TimelapseMode.Second, Timeout = DateTime.Now.AddMinutes(1), Value = 5 };
            int interval = tl.Value * 1000;
            while (DateTime.Now.CompareTo(tl.Timeout) < 0)
	    {                
                await cam.BeginProcessing(cam.Camera.StillPort, imgEncoder);
                await Task.Delay(interval);
            }  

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
            //Create our component pipeline.         
            resizer.ConfigureInputPort(MMALEncoding.MMAL_ENCODING_OPAQUE, MMALEncoding.MMAL_ENCODING_I420, cam.Camera.StillPort);
            resizer.ConfigureOutputPort(0, MMALEncoding.MMAL_ENCODING_I420, MMALEncoding.MMAL_ENCODING_I420, 0);
            
            imgEncoder.ConfigureOutputPort(0, MMALEncoding.MMAL_ENCODING_JPEG, MMALEncoding.MMAL_ENCODING_I420, 90);
                    
            cam.Camera.StillPort.ConnectTo(resizer);                    
            resizer.Outputs[0].ConnectTo(imgEncoder);
            cam.Camera.PreviewPort.ConnectTo(nullSink);
            cam.ConfigureCameraSettings();
                    
            await this.Cam.BeginProcessing(this.Cam.Camera.StillPort, imgEncoder);
        }

    });

    cam.Cleanup();
}
```

## Splitter Component

The `MMALSplitterComponent` connects exclusively to the video port of the camera component. From here, the splitter provides 4 output ports, allowing you to further extend your pipeline and produce up to 4 file outputs at any given time. 

**Note: The output ports of the splitter component must use OPAQUE encoding**

```
static void Main(string[] args)
{                        
    MMALCamera cam = MMALCamera.Instance;

    AsyncContext.Run(async () =>
    {                
        using (var handler = new VideoStreamCaptureHandler("/home/pi/video/", "avi"))
        using (var splitter = new MMALSplitterComponent(null))
        using (var vidEncoder = new MMALVideoEncoder(handler, new MMAL_RATIONAL_T(30, 1), DateTime.Now.AddSeconds(20)))
        using (var renderer = new MMALVideoRenderer())
        {
            //Create our component pipeline.         
            splitter.ConfigureInputPort(MMALEncoding.MMAL_ENCODING_I420, MMALEncoding.MMAL_ENCODING_I420, cam.Camera.VideoPort);
            splitter.ConfigureOutputPort(0, MMALEncoding.MMAL_ENCODING_OPAQUE, MMALEncoding.MMAL_ENCODING_I420, 0);
            
            vidEncoder.ConfigureInputPort(MMALEncoding.MMAL_ENCODING_OPAQUE, MMALEncoding.MMAL_ENCODING_I420, splitter.Outputs[0]);
            vidEncoder.ConfigureOutputPort(0, MMALEncoding.MMAL_ENCODING_H264, MMALEncoding.MMAL_ENCODING_I420, 10, 25000000);
                    
            cam.Camera.VideoPort.ConnectTo(splitter);
            splitter.Outputs[0].ConnectTo(vidEncoder);
            cam.Camera.PreviewPort.ConnectTo(renderer);
            cam.ConfigureCameraSettings();
                    
            await this.Cam.BeginProcessing(this.Cam.Camera.VideoPort, vidEncoder);
        }

    });

    cam.Cleanup();
}
```