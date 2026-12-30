# VR GreenScreen

[English](#english)

VR GreenScreen 是 Windows 桌面程式，用 AI 拿掉 VR 影片的背景，只留下人物。把處理好的影片放到 VR 頭戴裝置，用支援的播放器播放，影片裡的人就會出現在自己的房間裡。這種把影像疊在真實環境上的方式叫混合實境。

它處理的是 VR180 影片，也就是左右眼各有一個畫面、涵蓋前方 180 度的立體影片。選好影片、挑一個畫質等級，按下 Start 就會開始處理，也可以只處理其中一段，或一次排好幾支影片。

適合手上有 VR180 影片，想用混合實境觀看，或想把人物拿去剪輯、合成的人。影片都在自己的電腦上處理，不會上傳。

這個頁面只介紹功能。完整程式已經可以使用，原始碼沒有公開，有興趣的話可以[聯絡我](https://github.com/twtimlee/VR_GreenScreen-Public/issues/new)。

![VR GreenScreen 的操作介面，由上到下是輸入與輸出、畫質等級、Auto Tune 結果和待處理的影片清單](https://raw.githubusercontent.com/twtimlee/VR_GreenScreen-Public/images/interface.png)

<sub>介面文字是英文。上半部選影片和畫質等級，下半部是排好等待處理的影片。圖中的檔名、清單和數字都是示範資料，不是實測結果。</sub>

## 放進什麼，得到什麼

放進一支左右並排的 VR180 影片，會得到同樣解析度、去掉背景的影片，並保留原本的聲音。

![處理流程：左右並排的影片拆成左眼和右眼，各自由 AI 找出人物，再輸出成四種格式之一](https://raw.githubusercontent.com/twtimlee/VR_GreenScreen-Public/images/flow.png)

| 輸出 | 內容 | 適合用在 |
| --- | --- | --- |
| 綠幕影片（預設） | 背景換成純綠色的 MP4 | 支援色鍵的 VR 播放器（色鍵是把指定的顏色變透明） |
| 前景加透明度影片 | 兩個 MP4，一個是人物，另一個用灰階記錄每一點有多透明 | 支援外部透明度影片的 VR 播放器 |
| 透明 ProRes | 背景透明的 MOV（ProRes 4444，剪輯用的影片格式） | 剪輯和合成軟體（把不同來源的畫面疊在一起），檔案會比 MP4 大很多 |
| 遮罩 | 黑白影片，白色的部分是人物 | 檢查去背結果，或交給其他工具使用 |

操作介面預設輸出綠幕影片，其他格式要用指令列或設定檔選擇。

## 為什麼左右眼分開，又要參考前面的影格

影格就是組成影片的一張張畫面。

- **左右眼分開處理。** 把整個畫面當成一張圖去背，左右畫面的交界處常會出錯。程式先把兩眼拆開，各自去背後再拼回去。
- **參考前面的影格。** 每一格都單獨判斷的話，人物邊緣會忽大忽小，看起來像在閃爍。程式使用的模型會記住前面影格的資訊，減少這種閃爍。左右眼各記各的，不會混在一起。
- **處理邊緣的顏色。** 模型也會估算人物邊緣原本的顏色，減少舊背景的顏色殘留在頭髮和衣服邊緣。

## 功能

**用 Auto Tune 選畫質等級。** 先把影片停在頭髮這類細節多的畫面，再按 Auto Tune。程式會用六個等級處理同一格，列出每一級保留多少細節、速度差多少，並標出建議的等級。點一下就能看那一級的結果。選好之後，它會實際處理一小段，告訴你這台電腦每秒大約能處理幾格。結果會記住，不用每次重跑。

**在時間軸選起點和終點。** 拖曳 IN 和 OUT，只處理需要的段落，聲音也會裁到相同的範圍。目前的畫面可以存成原始解析度的圖片。

![時間軸：綠色是要處理的段落，藍色是目前播放位置](https://raw.githubusercontent.com/twtimlee/VR_GreenScreen-Public/images/timeline.png)

**用佇列排好幾支影片。** 佇列就是待處理的清單，可以加入不同影片、同一支影片的不同段落，或整個資料夾。程式會依序處理，顯示進度和預估剩餘時間。佇列會保存，關掉程式再打開還在。

**邊處理邊預覽。** 處理時會並排顯示原本的畫面和去背結果，不用等整支做完才發現不對。

**提早停止也能留下成果。** 按一次 Stop，程式會做完手上的幾格再收尾，已完成的部分可以播放，還沒開始的影片留在佇列裡。按第二次會強制停止，檔案可能無法播放。

## 速度

**自動決定一次處理幾格。** AI 運算由顯示卡負責。一次送多格給顯示卡可能比較快，但超出顯示記憶體反而會慢很多。程式會實測不同格數的速度和記憶體用量，選放得下又最快的，並記住測試結果。

**可以加裝 TensorRT。** TensorRT 是 NVIDIA 的 AI 加速套件，不裝也能使用。安裝後程式會自動採用，並固定一次處理一格。每遇到新的解析度或畫質等級，第一次要先準備幾分鐘，之後就能直接使用。

在 RTX 3060 Laptop 顯示卡上，以最高細節等級處理 4320 × 2160 的影片，實測從每秒 14.3 格提高到使用 TensorRT 後的 22 格。換成其他顯示卡、解析度或設定，結果會不同。

## 需求和限制

- 需要 Windows 電腦和 NVIDIA 顯示卡，去背和預設的影片編碼都會用到。測速使用的顯示卡有 6 GB 顯示記憶體。
- 這是先處理、再觀看的工具，不會在播放時即時去背。觀看用的 VR 播放器要另外準備。
- 模型是為人物設計的，其他物體不一定能完整留下。
- 等級越低處理越快，但頭髮這類細小邊緣會少一些細節。
- 立體影片只支援左右並排，不支援上下排列。

去背模型使用開源的 [Robust Video Matting](https://github.com/PeterL1n/RobustVideoMatting)，影片的讀取和輸出使用開源的影音工具 FFmpeg。

## 聯絡

對完整程式有興趣，或想問功能怎麼運作，可以[開一則 Issue](https://github.com/twtimlee/VR_GreenScreen-Public/issues/new)（需要 GitHub 帳號）。Issue 的內容所有人都看得到，請不要寫個人資料。

---

## English

VR GreenScreen is a Windows desktop program that uses AI to remove the background from VR video and keep only the person. Play the result on a VR headset, in a player that supports it, and the person appears in your own room. Showing video on top of your real surroundings like this is called mixed reality.

It works on VR180 video: stereo video with a separate picture for each eye, covering the 180 degrees in front of the camera. Choose a video, pick a quality level and press Start. You can also process just one part of a video, or line up several videos to run one after another.

It is for people who have VR180 videos and want to watch them in mixed reality, or who want to use the person in editing and compositing (combining pictures from different sources). All processing happens on your own computer, and nothing is uploaded.

This page is only an introduction. The full program works, but its source code is not public. If you are interested, [contact me](https://github.com/twtimlee/VR_GreenScreen-Public/issues/new).

![The VR GreenScreen window, showing input and output, the quality level, Auto Tune results and the queue](https://raw.githubusercontent.com/twtimlee/VR_GreenScreen-Public/images/interface.png)

<sub>The upper half is for choosing a video and a quality level; the lower half lists the videos waiting to be processed. All file names, entries and numbers shown are sample data, not measurements.</sub>

### What goes in, what comes out

You give it a side-by-side VR180 video. You get back a video at the same resolution without the background, with the original sound kept.

![Flow: the side-by-side video is split into left and right eye, AI finds the person in each, and the result is written in one of four formats](https://raw.githubusercontent.com/twtimlee/VR_GreenScreen-Public/images/flow.png)

| Output | What it is | Use it with |
| --- | --- | --- |
| Green background (default) | An MP4 with the background replaced by pure green | VR players that support chroma key, which turns one colour transparent |
| Foreground plus transparency video | Two MP4 files: the person, and a greyscale video that says how transparent each point is | VR players that support an external transparency video |
| Transparent ProRes | A MOV with a transparent background (ProRes 4444, a format for editing) | Editing and compositing software; files are much larger than MP4 |
| Mask | A black-and-white video where white is the person | Checking the result, or feeding other tools |

The window writes green-background video by default. The other formats are chosen from the command line or the settings file.

### Why each eye is separate, and why earlier frames matter

A frame is one of the still pictures that make up a video.

- **Each eye is processed on its own.** Treating the whole frame as one picture often causes errors where the left and right images meet. The program splits them, removes the background from each, and joins them again.
- **Earlier frames are taken into account.** If every frame were judged alone, the outline of the person would shift from frame to frame and appear to flicker. The model remembers information from earlier frames, which reduces this. Each eye has its own memory.
- **Edge colours are cleaned up.** The model also estimates the person's own colour along the outline, so less of the old background colour stays in hair and clothing edges.

### Features

**Auto Tune helps you choose a quality level.** Pause on a frame with fine detail, such as hair, and press Auto Tune. The program processes that frame at six levels, lists how much detail each one keeps and how fast it is by comparison, and marks a recommended level. Click a level to see its result. Once you choose, it processes a short section and tells you roughly how many frames per second to expect on your computer. The result is remembered.

**Set start and end points on the timeline.** Drag IN and OUT to process only the part you need; the sound is trimmed to match. You can also save the current frame as a full-resolution picture.

![The timeline: green is the part to process, blue is the current position](https://raw.githubusercontent.com/twtimlee/VR_GreenScreen-Public/images/timeline.png)

**Queue several videos.** Add different videos, several parts of the same video, or a whole folder. They are processed one after another, with progress and an estimate of the time left. The queue is still there after you close and reopen the program.

**Watch the result while it works.** The original and the processed picture are shown side by side during processing, so you can spot a problem before the whole video is done.

**Stop early and keep what is finished.** Press Stop once and the program completes the few frames it is working on, then closes the file properly so the finished part can be played. Videos that have not started stay in the queue. Pressing Stop again forces it to quit, and that file may not play.

### Speed

**It decides how many frames to process at once.** Sending several frames to the graphics card together can be faster, but going over its memory makes things much slower. The program measures the speed and memory use of different batch sizes, picks the fastest one that fits, and remembers the measurements.

**TensorRT is optional.** TensorRT is NVIDIA's software for running AI models faster. If it is installed, the program uses it automatically, one frame at a time. The first run at a new resolution or quality level needs several minutes of preparation; later runs reuse it.

On an RTX 3060 Laptop graphics card, a 4320 × 2160 video at the highest detail level was measured at 14.3 frames per second, and at 22 with TensorRT. Other cards, resolutions and settings will give different results.

### Requirements and limits

- It needs a Windows computer with an NVIDIA graphics card, which is used for both background removal and the default video encoding. The card used for the speed figures has 6 GB of memory.
- Videos are processed first and watched afterwards. It does not remove backgrounds live during playback, and you need a separate VR player to watch the result.
- The model is designed for people. Other objects may not be kept completely.
- Lower levels are faster but lose some detail in fine edges such as hair.
- Stereo video must be side by side. Top-and-bottom video is not supported.

Background removal uses the open-source model [Robust Video Matting](https://github.com/PeterL1n/RobustVideoMatting). Video reading and writing use FFmpeg, an open-source video tool.

### Contact

If you are interested in the full program or want to ask how something works, [open an Issue](https://github.com/twtimlee/VR_GreenScreen-Public/issues/new) (a GitHub account is needed). Issues are visible to everyone, so please do not include personal data.
