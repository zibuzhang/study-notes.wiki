## Path

### 设置路径

1. 保存 path 的文件  
   文件 | 说明
   --- | ----
   /etc/paths | 全局设置，对所有用户生效（建议修改这个文件）
   /etc/profile | 全局（公有）配置，不管是哪个用户，登录时都会读取该文件（建议不修改这个文件）
   /etc/bashrc | 全局（公有）配置，bash shell 执行时，不管是何种方式，都会读取此文件（一般在这个文件中添加系统级环境变量）。
   ~/.profile | 文件为系统的每个用户设置环境信息,当用户第一次登录时,该文件被执行，并从/etc/profile.d 目录的配置文件中搜集 shell 的设置。
   ~/.bash_profile | 该文件包含专用于你的 bash shell 的 bash 信息，当登录时以及每次打开新的 shell 时，该文件被读取
   ~/.bashrc | 每一个运行 bash shell 的用户执行此文件。当 bash shell 被打开时,该文件被读取。

    > 注意：
    >
    > 1. 重新打开一个 bash 即可生效的文件：/etc/bashrc、~/.bashrc
    > 1. 需要重启才能生效的文件：/etc/paths、/etc/profile、~/.profile、~/.bash_profile  
    >  特殊说明：与Linux不同，在Terminal.app中打开的所有shell都是登录shell（即：都会逐步调用所有的profile文件）
    > 1. 如果不想重启，可输入指令：source 文件名

1. PATH 的语法:
    ```
    //中间用冒号隔开，$PATH表示原有路径
    export PATH=$PATH:<PATH 1>:<PATH 2>:<PATH 3>:------:<PATH N>
    ```

### 获取路径：echo \$PATH

## 系统打开软件提示：无法打开“XXX”，因为无法确认开发者，或文件已损坏，请移至到废纸篓。解决方案：

1. 先确认系统设置 ➡️ 安全性与隐私的通用选项里，是否有“任何来源”选项，没有的话在终端中执行如下命令：

    ```
    sudo spctl --master-disable
    ```

1. 然后将 APP 拖到应用程序文件夹里，再打开试试，如果还不行，执行如下命令：

    ```
    // 后面是路径+APP完整名称
    sudo xattr -r -d com.apple.quarantine /Applications/Cornerstone.app
    ```
