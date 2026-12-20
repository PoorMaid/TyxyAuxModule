# 田园协议修改器 · 修改模块

跑在田园协议修改器容器里的 Xposed 模块。模块本身不装进系统，而是由主程序把 APK 内嵌进两个宿主，再在容器里对指定应用开作用域即可生效。免 root、不用 Magisk、不用 LSPosed。

## 版本 v12.55

- 版本号 145 / 12.55，随主程序 3.36 与 32 内核 2.20 一起分发
- 悬浮球改为挂宿主窗口：`onStop` / `onDestroy` 立即撤球，`onResume` 重建，位置保持；系统窗模式下每 3 秒核对前台是否仍是宿主
- 关于页新增「官方网站」「联系邮箱」两行，可直接点开；没有对应应用时复制到剪贴板并提示
- 容器内「立即刷新」会把本版本覆盖到所有空间

## 下载

[Releases](https://github.com/PoorMaid/TyxyAuxModule/releases) 取 `TyxyAuxModule-v12.55.apk`，附 `SHA256SUMS.txt`。整机安装请走主项目 [TyxyProtocolEditor](https://github.com/PoorMaid/TyxyProtocolEditor)，模块已内嵌，不需要单独装。

## 源码

`src/` 是本模块全部 Java 源码与 `AndroidManifest.xml`、`build.sh`。构建用包内离线工具链（aapt2 / d8 / zipalign / apksigner / ecj），需要：

```
<项目>/../buildenv/bt/android-9
<项目>/../buildenv/pf/android-11/android.jar
<项目>/../buildenv/ecj.jar
```

或用 `ANDBASE` 指向同样的目录结构。签名沿用 `模块签名_ks.p12`（别名 `ga`），换签名会让主程序覆盖安装失败，签名文件在发布包 `02-源码/构建底座/` 里，不进仓库。

## 结构速览

| 目录/文件 | 作用 |
| --- | --- |
| `Ball.java` / `BallSvc.java` | 悬浮球与服务，本轮重做的主体 |
| `Bridge.java` | 与宿主、容器的通信桥 |
| `WebBox.java` / `WebApi.java` / `WebKit.java` | 内置网页与 HTTP 接口层 |
| `Vm.java` | 虚拟机/反射相关能力 |
| `Auth.java` / `Sign.java` | 授权与签名校验 |
| `Set*.java` / `Cfg.java` | 设置与配置 |
| `Desk.java` / `Apps.java` / `Able.java` | 应用列表与作用域判定 |
