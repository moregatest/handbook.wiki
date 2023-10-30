# 在Linux與WSL2中安裝Tensorflow和Pytorch（含CUDA支持）

## 概覽

本指南提供了如何在Linux環境（包括 **WSL2 - Windows子系統用於Linux**）上安裝[Tensorflow](https://www.tensorflow.org/)和[Pytorch](https://pytorch.org/)並支持[NVIDIA GPU](https://www.nvidia.com/en-gb/graphics-cards/)的步驟。本文主要針對 **Ubuntu 22.04** 和 **WSL2（Windows 11）**，但應該也適用於更多/更少的相關版本。據我所查，目前還沒有全面一致的指南，希望這篇能幫助大家（也作為我自己的提醒）。

> 若要純粹在 **Windows 10/11**（不使用 **WSL**）上安裝，建議遵循[這個教程](https://www.youtube.com/watch?v=hHWkvEcDBO0)。

## GPU設定

### NVIDIA驅動

請安裝最新的[NVIDIA驅動程序](https://www.nvidia.com/Download/index.aspx)。以下是一些教程示例：
* **Linux** - 由Shahriar Shovon提供的[指南](https://linuxhint.com/install-nvidia-drivers-on-ubuntu/)，說明如何在 **Ubuntu 22.04 LTS** 上安裝和卸載 _NVIDIA驅動_。
* **Windows 11（WSL2使用者）** - 使用[GeForce Experience](https://www.nvidia.com/en-gb/geforce/drivers/)進行自動更新，或按照[官方指南](https://nvidia.custhelp.com/app/answers/detail/a_id/10/~/geforce-experience-driver-installation-failed.-how-do-i-manually-clean-install)手動更新。

### Cuda

[CUDA Toolkit](https://developer.nvidia.com/cuda-toolkit)可以按照官方指南安裝。**CUDA**與先前版本向後兼容，請安裝最新版本。
* **Linux** - 從[NVIDIA頁面](https://developer.nvidia.com/cuda-downloads?target_os=Linux)安裝 `deb`/`rpm`（最好是網絡版本）。如有需要，請查看[指南](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html)。
* **WSL2** - 在 **Windows 11** 上按照[這篇指南](https://ubuntu.com/tutorials/install-ubuntu-on-wsl2-on-windows-11-with-gui-support#1-overview)安裝 _WSL2_，然後按照[後續指南](https://ubuntu.com/tutorials/enabling-gpu-acceleration-on-ubuntu-on-wsl2-with-the-nvidia-cuda-platform#1-overview)安裝 _CUDA Toolkit_。

> **WSL2使用者注意**：正如官方_Ubuntu_指南中提到的，"使用的CUDA驅動程序是系統上已安裝的Windows驅動程序的一部分"，因此確保遵循這些步驟，因為安裝方式與單獨的 _Linux系統_ **不同**。

### CuDNN

從這裡開始，安裝對**Linux**和**WSL2**使用者都是相同的。只需再次遵循[官方指南](https://docs.nvidia.com/deeplearning/cudnn/install-guide/index.html)。為了簡單起見：
1. 確保您已註冊[NVIDIA Developer Program](https://developer.nvidia.com/developer-program)。
2. 按照[這裡](https://docs.nvidia.com/deeplearning/cudnn/install-guide/index.html#install-zlib-linux)指定的方法安裝 **Zlib**。
3. 在[這裡](https://developer.nvidia.com/rdp/cudnn-download)為最新的 **CUDA** 下載 `deb`\*/`rpm`（完成調查並接受條款）。
4. 按照[這裡](https://docs.nvidia.com/deeplearning/cudnn/install-guide/index.html#installlinux)指定的方法安裝下載的文件（不要安裝 `libcudnn8-samples`）。

> \*對於 _Debian_ 版本，請檢查架構類型（以下載正確的 `deb` 文件）：
```shell
$ dpkg --print-architecture
```

### 路徑設定與版本管理

將以下行添加到您的 `~/.profile` 或 `~/.bash_profile` 文件中（或者， `~/.bashrc` 也可以）：
```bash
# 將標頭位置添加到路徑變量
export PATH=$PATH:/usr/local/cuda/bin
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/cuda/lib64
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/cuda/include

# 如果您使用WSL2，取消註釋
# export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/lib/wsl/lib
```

> 注意，`/usr/local/` 應該包含最新的 **CUDA** 目錄，例如，目前是 `cuda-11.7`。也可能有 `/usr/local/cuda-11` 和 `/usr/local/cuda`，這些只是到最新 `cuda-X.Y` 目錄的簡單快捷方式。`cuda` 被選為導出路徑，因為如果有任何版本更改，`/usr/local/cuda` 應指向所選的版本。

您可以使用以下命令在 **CUDA** 和 **CuDNN** 版本之間切換（如果它們是從 `deb`/`rpm` 安裝的）：
* ```shell
  $ sudo update-alternatives --config cuda # 切換CUDA版本
  ```
* ```shell


  $ sudo update-alternatives --config libcudnn # 切換cuDNN版本
  ```

作為 **GPU設定** 的最後一步，請**重新啟動**。

## 軟件包和庫設定

### Conda

**Anaconda** 的安裝步驟如下（[官方指南](https://docs.conda.io/projects/conda/en/latest/user-guide/install/linux.html)）：
1. 下載適用於您的 _Linux_ 發行版的 [anaconda安裝程序](https://www.anaconda.com/products/distribution#Downloads)。
2. 運行安裝程序（將 `2022.05` 和 `x86_64` 替換為下載的版本）。
    ```shell
    $ bash Anaconda-2022.05-Linux-x86_64.sh # 在最後輸入 `yes` 以初始化conda
    ```
3. 您可以禁用基礎環境的自動啟動：
    ```shell
    $ conda config --set auto_activate_base false
    ```

如果您以後想要刪除它，只需刪除整個目錄：
```shell
$ rm -rf $CONDA_PREFIX # 確保在運行時禁用conda環境
```

> 您不必安裝 **Anaconda**，因為您可以為每個項目簡單地使用[虛擬環境](https://docs.python.org/3/library/venv.html)創建環境，但是[Anaconda](https://www.anaconda.com/products/distribution)或[Miniconda](https://docs.conda.io/en/latest/miniconda.html)使環境更容易管理，並且如果有任何GPU設定問題，也能緩解一些問題。

### Tensorflow

創建新的 **CONDA** 環境並安裝 _Tensorflow_（**CUDA 11.7** 或更新版本應向後兼容）：
```shell
$ conda create -n tf-ws python=3.10 # 目前Python 3.10.4是最新的
$ conda activate tf-ws
$ pip install tensorflow
```

要測試 _Tensorflow_ 是否支持GPU：
```shell
$ python
>>> import tensorflow
>>> tensorflow.test.is_gpu_available()
...
True
>>> exit()
$ conda deactivate
```

> **對於WSL2使用者**：應該會有有關 _NUMA_ 支持的警告，但它們可以被忽略，因為這是 **WSL2** 的一個小副作用。

### Pytorch

創建新的 **CONDA** 環境並安裝 _Pytorch_（**CUDA 11.7** 或更新版本應向後兼容）：
```shell
$ conda create -n torch-ws python=3.10 # 目前Python 3.10.4是最新的
$ conda activate torch-ws
$ pip install torch torchvision torchaudio --extra-index-url https://download.pytorch.org/whl/cu116
$ pip install [pytorch-lightning | pytorch-ignite] # 選擇其中之一（可選）
```

要測試 _Pytorch_ 是否支持GPU：
```shell
$ python
>>> import torch
>>> torch.cuda.is_available()
True
>>> exit()
$ conda deactivate
```
### 3. 驗證安裝

安裝完成後，確保一切運行順暢是很重要的。這不僅包括檢查GPU是否可用，還應該確保框架（TensorFlow和PyTorch）能正確運行基本操作。

#### 對於TensorFlow：

除了使用 `tensorflow.test.is_gpu_available()`，您也可以執行一個簡單的模型來確認安裝是否正確。

```python
import tensorflow as tf

# 創建一個簡單的模型
model = tf.keras.models.Sequential([
    tf.keras.layers.Flatten(input_shape=(28, 28)),
    tf.keras.layers.Dense(128, activation='relu'),
    tf.keras.layers.Dropout(0.2),
    tf.keras.layers.Dense(10)
])

# 編譯模型
model.compile(optimizer='adam',
              loss=tf.keras.losses.SparseCategoricalCrossentropy(from_logits=True),
              metrics=['accuracy'])

# 如果這些代碼能夠順利運行，則TensorFlow安裝沒有問題。
```

#### 對於PyTorch：

您可以嘗試執行以下程式碼以驗證安裝：

```python
import torch
import torchvision

# 創建一個簡單的模型
model = torch.nn.Sequential(
    torch.nn.Flatten(),
    torch.nn.Linear(28*28, 128),
    torch.nn.ReLU(),
    torch.nn.Dropout(0.2),
    torch.nn.Linear(128, 10)
)

# 如果這些代碼能夠順利運行，則PyTorch安裝沒有問題。
```

### 4. 卸載指南

如果您需要卸載任何已安裝的包或庫，或者需要回退到先前的版本，以下是如何操作的指南。

#### 卸載TensorFlow：

```shell
$ pip uninstall tensorflow
```

#### 卸載PyTorch：

```shell
$ pip uninstall torch torchvision torchaudio
```

#### 卸載CUDA和CuDNN：

對於Linux，您可以使用包管理器（例如，`apt`或`yum`）：

```shell
$ sudo apt-get remove --purge cuda
$ sudo apt-get remove --purge libcudnnX  # X 是版本號
```

對於WSL2，卸載可能會更複雜，因為CUDA驅動程序是Windows驅動程序的一部分。

#### 回退版本：

如果您需要回退到先前的版本，可以使用`pip`指定版本號進行安裝：

```shell
$ pip install tensorflow==X.Y.Z  # X.Y.Z 是版本號
$ pip install torch==X.Y.Z torchvision==A.B.C torchaudio==D.E.F  # X.Y.Z, A.B.C, D.E.F 是版本號
```


#### CuDNN用途解釋：

CuDNN（CUDA Deep Neural Network library）是由NVIDIA開發的一個用於深度神經網絡的GPU加速庫。它是專為深度學習框架（例如TensorFlow、PyTorch等）設計的，以提供高效能的基本操作，如卷積（Convolution）、激活函數（Activation Function）和張量變換（Tensor Transformation）。

### 主要特點：

1. **效能最佳化**：CuDNN利用NVIDIA GPU的高效能計算能力，對深度學習中的核心操作進行了最佳化。
   
2. **易於整合**：由於其API相對簡單，因此CuDNN可以容易地整合到各種深度學習框架中。

3. **版本兼容性**：與CUDA版本高度兼容，使開發人員能夠更容易地適應硬體和軟體的變化。

### 應用場景：

- 圖像識別
- 語音識別
- 自然語言處理
- 電腦視覺等

### 為何使用CuDNN：

- **速度**：CuDNN提供了高度最佳化的實現，這些實現在多數情況下比純CPU或者非最佳化的GPU實現要快。
  
- **開發效率**：它減少了開發者需要手動實現和最佳化這些底層操作的需求，從而加速了開發過程。

因此，CuDNN是高性能深度學習應用的關鍵組件之一。