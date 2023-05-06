Welcome to the Il2CppHookScripts wiki!

## Il2cppHook

### 基于 frida 的 libil2cpp.so 运行时解析脚本
 
#### Features 

- 解析 Unity 的方法 `m` / 类 `c` / 字段 `f` / 实例 `lfs`
- 解析 运行时方法参数 `b`
- 常用函数的（批量）Hook `B/BF`,修改函数返回值 `setFunctionRet...`
- 更方便的查找函数 `findMethods` 以及调用函数 `callFunction`
- 对象层级关系 `PrintHierarchy` / 类型层级关系 `showTypeParent`
- 结合frida以及方法信息反汇编 `showAsm`
- 常用Hook封装 `HookOnPointerClick/HookSetActive/B_Button...`
- 解析 挂载脚本 `showComponents alias s` `HookOnPointerClick/PrintHierarchyWithComponents`也有引入  <--- testing
- ...
-------

#### Install
```sh
$ npm install il2cpp-hooker -g
```
then you can use like this ↓

1. frida attch current app
```sh
$ fnp
```
2. frida spawn app of ${PackageName}
```sh
$ fnp ${PackageName}
```

-------

#### Compile
```sh
$ git clone https://github.com/axhlzy/Il2CppHookScripts.git
$ cd Il2cppHook/
$ npm install
$ npm run watch

$ frida -U -f com.xxx.xxx -l ../_Ufunc.js
OR
$ frida -FU -l ../_Ufunc.js
```

-------