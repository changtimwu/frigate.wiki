## basics
* trace in this way
```
grep -r ffmpeg `find . -name "*.py"`
```
* 

## quite a lot presets
* https://github.com/changtimwu/frigate/blob/dev/frigate/ffmpeg_presets.py
* code clip
```py
  "preset-intel-qsv-h264": "ffmpeg -hide_banner {0} -c:v h264_qsv -g 50 -bf 0 -profile:v high -level:v 4.1 -async_depth:v 1 {1}",
    "preset-intel-qsv-h265": "ffmpeg -hide_banner {0} -c:v h264_qsv -g 50 -bf 0 -profile:v high -level:v 4.1 -async_depth:v 1 {1}",
```

## popen
* https://github.com/changtimwu/frigate/blob/dev/frigate/video.py#L74
```py
import subprocess as sp
...
        process = sp.Popen(
            ffmpeg_cmd,
            stdout=sp.DEVNULL,
            stderr=logpipe,
            stdin=sp.DEVNULL,
            start_new_session=True,
        )
```

## thread
https://github.com/changtimwu/frigate/blob/dev/frigate/video.py#L282
```py
        self.capture_thread = CameraCapture(
            self.camera_name,
            self.ffmpeg_detect_process,
            self.frame_shape,
            self.frame_queue,
            self.camera_fps,
            self.skipped_fps,
            self.stop_event,
        )
```

