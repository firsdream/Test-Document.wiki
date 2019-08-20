获取设备信息

`adb devices`

重启机器

`adb reboot`

查看 log

`adb logcat`

清除机器中所有 crash log

`adb logcat -c`

安装 apk

`adb install <apk的本地存放路径>`

卸载 apk

`adb uninstall <apk名称>`

获取 CPU 信息

`adb shell cat /proc/cpuinfo`

获取设备型号

`adb shell getprop ro.product.model`

截图并存储到指定目录

`adb shell screencap -p <output_file>`

获取屏幕分辨率

`adb shell wm size`

获取屏幕密度

`adb shell wm density`

查看设备的 CPU 和内存占用情况

`adb shell top`

查看内存占用前 6 的 app

`adb shell top -m 6`

查询各进程内存使用情况

`adb shell procrank`

查看进程列表

`adb shell ps`

查看指定进程状态

`adb shell ps -x [com.zhihu.android]`

查看当前内存占用

`adb shell cat /proc/meminfo`

从本地复制文件到设备

`adb push <local> <remote>`

从设备复制文件到本地

`adb pull <remote>  <local>`

列出目录下的文件和文件夹，等同于dos中的dir命令

`adb shell ls`

进入文件夹，等同于dos中的cd 命令

`adb shell cd <folder>`

查看wifi密码

`adb shell cat /data/misc/wifi/*.conf`
