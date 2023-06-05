好的，以下是一個使用 JSON 格式來設定兩組圖片和播放時間的範例：

首先，我們定義一個 JSON 對象來存儲圖片和播放時間的資訊：

```javascript
var data = [
  {
    "container": ".swiper1",
    "images": ["image1.jpg", "image2.jpg", "image3.jpg"],
    "duration": 30
  },
  {
    "container": ".swiper2",
    "images": ["image4.jpg", "image5.jpg", "image6.jpg"],
    "duration": 60
  }
];
```

然後，我們可以遍歷這個 JSON 對象，為每組圖片創建一個 Swiper 實例：

```javascript
var swipers = [];

data.forEach(function(group) {
  // 計算每張圖片的延遲時間
  var delay = group.duration / group.images.length * 1000;

  // 創建 swiper
  var swiper = new Swiper(group.container, {
    autoplay: {
      delay: delay,
    },
    // 其他選項...
  });

  // 將 swiper 添加到陣列中
  swipers.push(swiper);
});
```

最後，我們可以使用一個按鈕來控制所有的 Swiper 實例：

```javascript
// 當按鈕被點擊時，開始播放
document.querySelector('.start-button').addEventListener('click', function() {
  swipers.forEach(function(swiper) {
    swiper.autoplay.start();
  });
});
```

請注意，這只是一個基本的示例，您可能需要根據您的具體需求來調整這些代碼。例如，您可能需要添加錯誤處理代碼，或者在滑塊播放時禁用按鈕等。如果您需要更具體的幫助，請讓我知道！