ZLS est un protocole de transmission de flux vidéo et audio réseau pensé pour les conditions du streaming dans de mauvaises conditions.

Wiki de travail.


```bash
ffmpeg -vaapi_device /dev/dri/renderD128 -f video4linux2 -i /dev/video0 -vf 'format=nv12|vaapi,hwupload' -map 0 -c:v h264_vaapi -r 30 -strftime 1 -f segment -segment_time 5 -segment_format mkv -metadata "ORG.MYOPENBACKBACK.LABEL=MOB" segs/out%s.mkv
```