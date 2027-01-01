# 京东与淘宝调研助手

京东支持扩展采集。淘宝和天猫支持手动浏览，由侧栏收集当前详情页的图片和可见画面。工作台在本机识别文字，支持复核并合并导出 Excel。

## 安装和使用

在 [Releases](../../releases) 下载 Windows x64 便携包。右键选择「全部解压」，打开 JD-Research 文件夹，双击「启动京东调研.cmd」。在 Edge 打开 edge://extensions/，开启开发人员模式，再加载包内的 browser-extension 文件夹。

完整步骤和故障排查见[安装与使用说明](安装与使用说明.html)。便携包内置 Python 和 OCR 模型。使用京东和淘宝功能时，请在 Edge 登录自己的对应平台账号。

## 从源码运行

在 Windows x64 上使用 Python 3.13，运行以下命令。源码方式首次识别时可能需要下载 RapidOCR 模型。

    python -m pip install -r requirements.txt
    python app/start.py

工作台地址为 http://127.0.0.1:18777/ 。任务记录和截图保存在本机 data 目录。
