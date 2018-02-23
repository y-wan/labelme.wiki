### 中文安装及使用说明

[原版英文说明](https://github.com/wkentaro/labelme)

#### 安装条件

- 操作系统：Ubuntu / Mac OS / Windows
- 系统上已安装Python：推荐Python3.6，通过[https://www.python.org/](https://www.python.org/)下载安装；也可以直接点下面对应的链接下载安装
    - Windows: [Python3](https://www.python.org/ftp/python/3.6.4/python-3.6.4.exe) / [Python2](https://www.python.org/ftp/python/2.7.14/python-2.7.14.msi)
    - Mac OS X 64位: [Python3](https://www.python.org/ftp/python/3.6.4/python-3.6.4-macosx10.6.pkg) / [Python2](https://www.python.org/ftp/python/2.7.14/python-2.7.14-macosx10.6.pkg)
    > 注意：请在初始安装界面勾选Add Python x.x to Path，并使用默认方式安装，以避免后续步骤中不必要的麻烦。
- 已安装Python库：PyQt4 / PyQt5（推荐PyQt5）
    - 在Python3.5+的64-bit Linux, macOS, 32-bit / 64-bit Windows上可以直接通过命令行的`pip3 install pyqt5`安装PyQt5
    - 其他方式安装PyQt5请参见
        1. https://github.com/pyqt/python-qt5/wiki/Installation
        2. https://www.riverbankcomputing.com/software/pyqt/download5

#### 安装步骤

1. clone这个仓库，或者依次点击页面右上方的Clone or Download->Download ZIP并解压下载的ZIP文件。
2. 通过命令行（Windows下可通过Ctrl+R组合键打开“运行”窗口，输入`cmd`后回车，以打开命令行窗口）安装上一步得到的labelme文件夹，例如：
    ```shell
    cd labelme  # 切换目录到上一步得到的labelme文件夹内
    pip3 install .  # 通过python3的pip工具安装labelme
    ```

#### 使用说明

1. 通过在命令行输入`labelme`并回车打开标注软件（标注过程中请不要关闭命令行窗口）。
2. 单击Open按钮或者File->Open菜单打开要标注的图片。
3. 点击Create Polygons按钮后在加载得到的图片上绘制第一个标注区域的多边形轮廓线，闭合图形时在弹出的对话框中输入标签名称，点击OK确定。继续绘制以标注该图片中其余的待标注区域。
4. 如果需要修改已标注区域，可以点击Edit Polygons按钮后，单击按住待修改的标注区域内部并拖动，以移动整个多边形的位置；单击按住待修改的区域顶点并拖动，以移动该区域上的单个顶点。
5. 标注完毕后，单击Save按钮，自定义标注文件名称后保存为`[名称].json`格式的文件。默认标注文件名称与图片文件名相同（不含后缀）。
6. 重复2-5步继续标注余下的图片。

提醒：如果想要检查已标注的图片或对其进行修改，请通过Open按钮或File->Open菜单打开与该图片相应的json文件。