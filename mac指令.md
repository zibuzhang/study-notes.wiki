## Path
### 设置路径
1. 保存path的文件  
    文件 | 说明
    --- | ----
    /etc/paths | 全局设置，对所有用户生效（建议修改这个文件）
    /etc/profile | 全局（公有）配置，不管是哪个用户，登录时都会读取该文件（建议不修改这个文件）
    /etc/bashrc | 全局（公有）配置，bash shell执行时，不管是何种方式，都会读取此文件（一般在这个文件中添加系统级环境变量）。
    ~/.profile | 文件为系统的每个用户设置环境信息,当用户第一次登录时,该文件被执行，并从/etc/profile.d目录的配置文件中搜集shell的设置。
    ~/.bash_profile | 该文件包含专用于你的bash shell的bash信息，当登录时以及每次打开新的shell时，该文件被读取
    ~/.bashrc | 每一个运行bash shell的用户执行此文件。当bash shell被打开时,该文件被读取。
    > 注意：
    > 1. 重新打开一个bash即可生效的文件：/etc/bashrc、~/.bashrc
    > 1. 需要重启才能生效的文件：/etc/paths、/etc/profile、~/.profile、~/.bash_profile
    > 1. 如果不想重启，可输入指令：source 文件名
    
1. PATH的语法:  
    ```
    //中间用冒号隔开，$PATH表示原有路径
    export PATH=$PATH:<PATH 1>:<PATH 2>:<PATH 3>:------:<PATH N>
    ```

### 获取路径：echo $PATH