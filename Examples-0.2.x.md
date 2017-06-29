# Examples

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
            imgEncoder.ConfigureOutputPort(MMALEncoding.MMAL_ENCODING_JPEG, MMALEncoding.MMAL_ENCODING_I420);
                    
            cam.Camera.StillPort.ConnectTo(imgEncoder);                    
            cam.Camera.PreviewPort.ConnectTo(nullSink);
                    
            await cam.TakePicture(cam.Camera.StillPort);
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
        using (var imgCaptureHandler = new ImageStreamCaptureHandler("/home/pi/images/", "jpg"))
        using (var imgEncoder = new MMALImageEncoder(imgCaptureHandler))
        using (var nullSink = new MMALNullSinkComponent())
        {
            //Create our component pipeline.         
            imgEncoder.ConfigureOutputPort(MMALEncoding.MMAL_ENCODING_JPEG, MMALEncoding.MMAL_ENCODING_I420);
                    
            cam.Camera.StillPort.ConnectTo(imgEncoder);                    
            cam.Camera.PreviewPort.ConnectTo(nullSink);
                  
            //Take images every 5 seconds for 1 minute.
            var tl = new Timelapse { Mode = TimelapseMode.Second, Timeout = DateTime.Now.AddMinutes(1), Value = 5 };
            await cam.TakePictureTimelapse(cam.Camera.StillPort, tl);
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
            imgEncoder.ConfigureOutputPort(MMALEncoding.MMAL_ENCODING_JPEG, MMALEncoding.MMAL_ENCODING_I420);
                    
            cam.Camera.StillPort.ConnectTo(imgEncoder);                    
            cam.Camera.PreviewPort.ConnectTo(nullSink);
                    
            //Take images continually for the next 3 minutes.
            await cam.TakePictureTimeout(cam.Camera.StillPort, DateTime.Now.AddMinutes(3));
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
            imgEncoder.ConfigureOutputPort(MMALEncoding.MMAL_ENCODING_JPEG, MMALEncoding.MMAL_ENCODING_I420);
                    
            cam.Camera.StillPort.ConnectTo(imgEncoder);                    
            cam.Camera.PreviewPort.ConnectTo(nullSink);

            await cam.TakePicture(cam.Camera.StillPort);
        }

        using (var imgCaptureHandler = new ImageStreamCaptureHandler("/home/pi/images/", "bmp"))
        using (var imgEncoder = new MMALImageEncoder(imgCaptureHandler))
        using (var nullSink = new MMALNullSinkComponent())
        {
            //Create our component pipeline.         
            imgEncoder.ConfigureOutputPort(MMALEncoding.MMAL_ENCODING_BMP, MMALEncoding.MMAL_ENCODING_RGB32);
                    
            cam.Camera.StillPort.ConnectTo(imgEncoder);                    
            cam.Camera.PreviewPort.ConnectTo(nullSink);

            await cam.TakePicture(cam.Camera.StillPort);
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
        using (var vidEncoder = new MMALVideoEncoder(vidCaptureHandler, new MMAL_RATIONAL_T(25, 1)))
        using (var renderer = new MMALVideoRenderer())
        {
            //Create our component pipeline. Here we are using the H.264 standard with a YUV420 pixel format. The video will be taken at 25mb/s at the highest quality setting (10).
            vidEncoder.ConfigureOutputPort(MMALEncoding.MMAL_ENCODING_H264, MMALEncoding.MMAL_ENCODING_I420, 25000000, 10);

            cam.Camera.VideoPort.ConnectTo(vidEncoder);
            cam.Camera.PreviewPort.ConnectTo(renderer);
                                      
            //Take video for 3 minutes.
            await cam.TakeVideo(cam.Camera.VideoPort, DateTime.Now.AddMinutes(3));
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
        using (var vidEncoder = new MMALVideoEncoder(vidCaptureHandler, new MMAL_RATIONAL_T(25, 1)))
        using (var renderer = new MMALVideoRenderer())
        {
            //Create our component pipeline. Here we are using the H.264 standard with a YUV420 pixel format. The video will be taken at 25mb/s at the highest quality setting (10).
            vidEncoder.ConfigureOutputPort(MMALEncoding.MMAL_ENCODING_H264, MMALEncoding.MMAL_ENCODING_I420, 25000000, 10);

            cam.Camera.VideoPort.ConnectTo(vidEncoder);
            cam.Camera.PreviewPort.ConnectTo(renderer);
                                      
            //Record video for 1 minute, using segmented video record to split into multiple files every 30 seconds.
            await cam.TakeVideo(cam.Camera.VideoPort, DateTime.Now.AddMinutes(1), new Split { Mode = TimelapseMode.Second, Value = 30 });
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
        using (var vidEncoder = new MMALVideoEncoder(vidCaptureHandler, new MMAL_RATIONAL_T(25, 1)))
        using (var renderer = new MMALVideoRenderer())
        {
            //Create our component pipeline. Here we are using the H.264 standard with a YUV420 pixel format. The video will be taken at 25mb/s at the highest quality setting (10).
            vidEncoder.ConfigureOutputPort(MMALEncoding.MMAL_ENCODING_H264, MMALEncoding.MMAL_ENCODING_I420, 25000000, 10);

            cam.Camera.VideoPort.ConnectTo(vidEncoder);
            cam.Camera.PreviewPort.ConnectTo(renderer);
                                      
            //Take video for 3 minutes.
            await cam.TakeVideo(cam.Camera.VideoPort, DateTime.Now.AddMinutes(3));
        }

        using (var vidCaptureHandler = new VideoStreamCaptureHandler("/home/pi/videos/", "mjpeg"))
        using (var vidEncoder = new MMALVideoEncoder(vidCaptureHandler, new MMAL_RATIONAL_T(25, 1)))
        using (var renderer = new MMALVideoRenderer())
        {
            //Create our component pipeline. Here we are using the H.264 standard with a YUV420 pixel format. The video will be taken at 25mb/s at the highest quality setting for MJPEG (90).
            vidEncoder.ConfigureOutputPort(MMALEncoding.MMAL_ENCODING_MJPEG, MMALEncoding.MMAL_ENCODING_I420, 25000000, 90);

            cam.Camera.VideoPort.ConnectTo(vidEncoder);
            cam.Camera.PreviewPort.ConnectTo(renderer);
                                      
            //Take video for 3 minutes.
            await cam.TakeVideo(cam.Camera.VideoPort, DateTime.Now.AddMinutes(3));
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
        using (var vidEncoder = new MMALVideoEncoder(ffCaptureHandler, new MMAL_RATIONAL_T(25, 1)))
        using (var renderer = new MMALVideoRenderer())
        {
            //Create our component pipeline. Here we are using the H.264 standard with a YUV420 pixel format. The video will be taken at 25mb/s at the highest quality setting (10).
            vidEncoder.ConfigureOutputPort(MMALEncoding.MMAL_ENCODING_H264, MMALEncoding.MMAL_ENCODING_I420, 25000000, 10);

            cam.Camera.VideoPort.ConnectTo(vidEncoder);
            cam.Camera.PreviewPort.ConnectTo(renderer);
                                      
            //Take video for 3 minutes.
            await cam.TakeVideo(cam.Camera.VideoPort, DateTime.Now.AddMinutes(3));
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
        using (var vidEncoder = new MMALVideoEncoder(ffCaptureHandler, new MMAL_RATIONAL_T(25, 1)))
        using (var renderer = new MMALVideoRenderer())
        {
            vidEncoder.ConfigureOutputPort(MMALEncoding.MMAL_ENCODING_H264, MMALEncoding.MMAL_ENCODING_I420, 25000000, 10);

            cam.Camera.VideoPort.ConnectTo(vidEncoder);
            cam.Camera.PreviewPort.ConnectTo(renderer);
                                      
            //Take video for 3 minutes.
            await cam.TakeVideo(cam.Camera.VideoPort, DateTime.Now.AddMinutes(3));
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
            imgEncoder.ConfigureOutputPort(MMALEncoding.MMAL_ENCODING_JPEG, MMALEncoding.MMAL_ENCODING_I420);
                    
            cam.Camera.StillPort.ConnectTo(imgEncoder);                    
            cam.Camera.PreviewPort.ConnectTo(nullSink);
                    
            var tl = new Timelapse { Mode = TimelapseMode.Second, Timeout = DateTime.Now.AddMinutes(5), Value = 10 };
            await cam.TakePictureTimelapse(cam.Camera.StillPort, tl);
            
            //Process all images captured into a video at 2fps.
            imgCaptureHandler.ImagesToVideo("/home/pi/images/", 2);
        }

    });

    cam.Cleanup();
}

```
