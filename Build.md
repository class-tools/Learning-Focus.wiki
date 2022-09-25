**此页面适合测试人员 / 开发人员 / 贡献者阅读。**

### 环境

* Windows 7+ (推荐 10 / 11)

* Python 环境 (推荐 3.9)

* 依赖 PIP 包 ([`requirements.txt`](https://github.com/class-tools/Learning-Focus/blob/master/requirements.txt))

* PyInstaller

* 依赖文件

### 配置

PyInstaller 生成的 SPEC 文件 `Analysis` 模块 `binaries` 参数需添加 Face Recognition 包的模型文件。

_我的 Python 路径：`C:\Miniconda3`。_

```python
binaries = [
('C:\\Miniconda3\\Lib\site-packages\\face_recognition_models\\models\\dlib_face_recognition_resnet_model_v1.dat', './face_recognition_models/models'),
('C:\\Miniconda3\\Lib\site-packages\\face_recognition_models\\models\\mmod_human_face_detector.dat', './face_recognition_models/models'),
('C:\\Miniconda3\\Lib\site-packages\\face_recognition_models\\models\\shape_predictor_5_face_landmarks.dat', './face_recognition_models/models'),
('C:\\Miniconda3\\Lib\site-packages\\face_recognition_models\\models\\shape_predictor_68_face_landmarks.dat', './face_recognition_models/models')
]
```

_可以更改 Windows 平台可执行文件的图标为 `learning_focus.ico`。_

**其它配置无需更改。**

### 运行

构建完毕会生成可执行文件，请将其放入包含其它依赖文件的文件夹下，双击即可运行（也可从命令行启动）。

_**若有任何问题欢迎与项目维护人员联系！**_