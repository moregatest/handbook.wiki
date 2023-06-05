以下是一個 shell 指令，它將讀取指定目錄中的 JPEG 圖片，並將它們轉換成一個 MP4 視頻。這個指令會自動計算圖片的數量，並根據你指定的視頻時間來計算每張圖片的顯示時間。

```bash
#!/bin/bash

# 圖片目錄
image_dir=$1

# 影片輸出目錄
output_dir=$2

# 影片時間（秒）
video_duration=$3

# 計算圖片數量
image_count=$(ls $image_dir/*.jpg | wc -l)

# 計算每張圖片的顯示時間（秒）
frame_rate=$(echo "scale=2; $image_count / $video_duration" | bc)

# 轉換圖片為 MP4 視頻
ffmpeg -r $frame_rate -pattern_type glob -i "$image_dir/*.jpg" -c:v libx264 -vf "fps=25,format=yuv420p" "$output_dir/output.mp4"
```

你可以將這個指令保存為一個 shell 腳本（例如，`convert_images_to_video.sh`），然後在命令行中運行它，並提供圖片目錄、影片輸出目錄和影片時間作為參數。例如：

```bash
bash convert_images_to_video.sh /path/to/images /path/to/output 20
```

這個指令將會讀取 `/path/to/images` 目錄中的 JPEG 圖片，並將它們轉換成一個 20 秒的 MP4 視頻，然後將視頻保存到 `/path/to/output` 目錄中。

請注意，這個指令假設你的圖片都是 JPEG 格式，並且它們的擴展名是 `.jpg`。如果你的圖片是其他格式，或者它們的擴展名不同，你需要修改 `-i` 參數以匹配你的圖片的實際格式和擴展名。