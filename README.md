# Body ABC · 用身体和声音学字母

浏览器体感英语小游戏，目前有字母 S 的四关：拍泡泡、喂蛇、滑板、墨镜。

- 画面和声音只在设备本地处理，不录像、不上传
- 姿态识别：MediaPipe Pose；/s/ 的判断只看声音频率，不做语音识别
- 需要 https 网址和摄像头、麦克风权限

`model/` 内为 MediaPipe Pose 0.5.1675469404 的原始文件（Google，Apache License 2.0），其中 wasm 做了 gzip 压缩。
