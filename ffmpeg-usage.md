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
