# Tesseract OCR for Windows AMD64

本仓库提供 [Tesseract OCR](https://github.com/tesseract-ocr/tesseract) 的 **Windows AMD64（x86-64）版本下载**。

Tesseract 是一款开源的光学字符识别（OCR）引擎，可用于识别图片中的文字。

> 本仓库仅提供 Windows AMD64 版本的下载，不提供其他操作系统或处理器架构的版本。


## 使用

安装或解压完成后，在终端中运行以下命令，查看是否可以正常使用：

```powershell
tesseract --version
```

如果系统提示找不到 `tesseract`，可以使用 `tesseract.exe` 的完整路径运行，或将其所在目录添加到系统 `PATH` 环境变量。

查看当前可用的识别语言：

```powershell
tesseract --list-langs
```

识别图片并将结果保存为文本文件：

```powershell
tesseract image.png output -l eng
```

执行后会生成 `output.txt`。识别其他语言需要安装对应的 `.traineddata` 语言数据文件。语言数据可从 [tessdata 仓库](https://github.com/tesseract-ocr/tessdata)获取。

## 上游项目

- 项目地址：[tesseract-ocr/tesseract](https://github.com/tesseract-ocr/tesseract)
- 项目文档：[Tesseract OCR Documentation](https://tesseract-ocr.github.io/)

本仓库是独立的下载资源仓库，并非 Tesseract 官方项目。

## 许可证

Tesseract 项目源码采用 [Apache License 2.0](https://github.com/tesseract-ocr/tesseract/blob/main/LICENSE) 许可证。

发布包中包含的第三方依赖或语言数据可能适用各自的许可证，请以相关文件和上游项目说明为准。
