#### 记录在线依赖库创建过程
#####  1.本地创建完成安卓工程.**依赖库作为一个单独模块添加到此工程内(只能有一个单独模块)**
##### 2.创建或关联远程仓库(可以为私有库)并提交代码
##### 3.通过**标记**等发布版本(未发布版本前可以使用branchName-SNAPSHOT版本进行测试)
##### 4.登录JitPack (https://jitpack.io) 账户开始编译指定**标记**的架构包
##### 5.依赖工程添加远端仓库
`allprojects
`{
`   repositories
`   {
`      google()
`      jcenter()
`      maven {url'https://jitpack.io'}  
`}
##### 6.引用指定**标记**的在线库
implementation 'com.github.ZYFDude:OnlineJar:1.0.1'
