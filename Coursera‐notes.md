# Week1
## 深度學習簡介
深度學習一般指的是類神經網路，例如數筆房價對房子大小的散分布圖，x為房子大小，y為房價，把x輸入到一個神經元（neuron）得到y，透過線性迴歸找出其趨勢，這就是最簡單的類神經網路，當我們想輸入其他的特徵，例如房子的地點、房間數量，就可以把神經元堆疊在一起，得到比較大的類神經網路。
## 監督式學習
監督式學習指的是電腦從資料（input）中學習後做出預測（output）。

### 一些基本的模型：
* Standard NN：標準的神經網路結構
* Convolutional NN（CNN）：卷積神經網絡，可用於圖片辨識
* Recurrent NN（RNN）：循環神經網路，可用於時間序列分析

### 原始資料種類：
* structured data：資料的數值具有意義，例如價格、年齡
* unstructured data：資料的數值沒有直接的意義，例如聲音、圖片、文字

_note：unstructured data在機器學習的難度比structured data高許多。_