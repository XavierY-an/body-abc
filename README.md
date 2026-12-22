# Body ABC · 用身体和声音学字母

给 4 到 6 岁、零基础孩子的体感英语字母课。首页是 A 到 Z 的字母墙，点一个字母进入那一课。

- 已有：S（Suki's Sock）、A（Annie's Apple）、T（Tiko's Tent）、P（Pip's Pizza）
- 每课四段：学发音、学单词、玩游戏、演故事（补全句子带三级提示）
- 推荐顺序 s a t p i n m d g o c k e u r h b f l j v w x y z q（学完前四个就能拼 sat、pat、tap）
- 画面和声音只在设备本地处理，不录像、不上传
- 姿态识别：MediaPipe Pose；发音判断：每个字母一个约 60 KB 的小模型，在手机上运行
- 角色、图画和故事都是原创，全部用代码画；中文旁白来自阿里云百炼（MiniMax），英文来自 Kokoro
- 需要 https 网址和摄像头、麦克风权限

目录：`lesson-s/` `a/` `t/` `p/` `i/` `n/` `m/` `d/` `g/` `o/` 是各字母的课，`old/` 是最早的 S 小游戏，`hero/` 是变身特效。

`model/` 内为 MediaPipe Pose 0.5.1675469404 的原始文件（Google，Apache License 2.0），其中 wasm 做了 gzip 压缩。
