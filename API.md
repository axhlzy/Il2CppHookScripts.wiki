#### API

##### Contents

  1. 基础函数
     * [i() == list_images : 列出所有的 Images](#list_images)
     * [c() == list_classes : 列出所有的 Classes](#list_classes)
     * [m() == list_methods : 列出所有的 Methods](#list_methods)
     * [f() == list_fields : 列出所有的 Fields](#list_fields)
     * [findClass(className) : 查找类,一般配合 m() 使用 , m(findClass('className')) === m('className')](#findClass)
     * [findMethod / find_method : 根据类名查找相关的函数](#findMethod)
     * [printExp : 查找名称为参数的函数,比较慢，但是方便](#printExp)
     * [getApkInfo : 获取 apk 信息](#getApkInfo)
     * [callFunction : 函数调用](#callFunction)
     * [showAsm : 基于frida.Instruction结合unity函数信息的反汇编](#showAsm)
     * [showMethodInfo / MethodToShow : 查看MethodInfo信息（后者多用在findMethod）](#MethodInfo)
     * [showTypeParent : 查看上级类型，参数为实例指针](#showTypeParent)
     * [showComponents : 查看挂载的脚本](#showComponents)
  2. 断点函数
     * [B : breakPoint 断点函数类 / b : 断点指定的一个函数](#bp)
     * [n/nn : nop 指定的一个函数](#np)
     * [breakInline : InlineHook](#breakInline)
     * [breakWithArgs : 带参数断点](#breakWithArgs)
     * [breakWithStack : 带堆栈断点](#breakWithStack)
     * [dlopen.ts : 提供早期函数hook位置的回调](#dlopen)
     * [watch/watchDisabled : MemoryAccessMonitor的简单封装（arm32易崩）](#watch)
     * [StalkerTracePath : StalkerTrace封装,分析调用顺序](#StalkerTracePath)
     * [StalkerTraceEvent : StalkerTraceEvent,分析事件](#StalkerTraceEvent)
  3. 常用函数Hook的封装
     * [HookOnPointerClick ：Hook 点击事件](#HookOnPointerClick)
     * [HookDebugLog : Hook Debug.Log](#HookDebugLog)
     * [HookSetActive : Hook SetActive](#HookSetActive)
     * [HookPlayerPrefs : Hook PlayerPrefs](#HookPlayerPrefs)
     * [B_Button : HookOnPointerClick to get actions](#B_Button)
     * [PrintHierarchy : 打印当前场景的层级结构](#PrintHierarchy)
     * [showArray : 打印Array](#showArray)
     * ...
  4. Module/Thread相关
     * [listModule : (filterName?: string) => void](#listModule)
     * [listModules : (moduleName: string, printItems?: number) => void](#listModules)
     * [listThreads : (maxCountThreads?: number) => void](#listThreads)
     * [attachCurrentThread : Il2Cpp.Api._threadCurrent()](#attachCurrentThread)
     * [findExport : (exportName: string, moduleName?: string, callback?: (exp: ModuleExportDetails) => void) => void](#findExport)
     * [findImport : (moduleName: string, importName?: string) => void](#findImport)
  5. lf 系列 （list fields ... ）
     * [lfs => Il2cppHook\agent\bridge\fix\parseFields.ts](#lfs)
     * ...
  6. 其他
     * [get = httpGet / post = httpPost : get/post请求，不需要时注释减小体积](#httpGet)
     * [allocCStr / allocUStr / allocVector / alloc / alloc : 分配字符串，分配内存]()
     * [dumpSo / dumpMem : dump So / dump mem]()
     * [HookJavaLog / HookMotionEvent / findJavaClass]()
     * [iterClassLoader / listClassLoader ...]()
     * [system/systemSU : 执行cmd命令]()
     * [Toast : 弹出Toast]()
  

--- 
#### Examples

- **i() == list_images 不带参数即列出所有的 Images** <a id="list_images"></a>
  
    ![list_images](img/list_images.png)

- **c() == list_classes 列出所有的类 list_classes(ptr/strFilter)** <a id="list_classes"></a>
  
    ![list_classes](img/list_classes.png)

- **m() == list_methods 列出所有的方法** <a id="list_methods"></a>
  
    ![list_methods](img/list_methods.png)

- **f() == list_fields 列出所有的字段** <a id="list_fields"></a>
  
    ![list_fields](img/list_fields.png)

- **findClass(className) 查找类,一般配合m()使用  m(findClass('className')) === m('className')** <a id="findClass"></a>
  
    ![findClass](img/findClass.png)

- **findMethod 新版 / find_method 旧版** <a id="findMethod"></a>
  
    ![findMethod](img/findMethod.png)

- **printExp 作为findMethod的补充版，方便查找函数** <a id="printExp"></a>
    - 第一个参数是查找的函数名
        ![findMethod](img/printExp_0.png)
    - 第二个参数标识是否全局查找（默认在常用的函数中查找，因为是遍历嘛，这样可以有效提高查找速度）
        ![findMethod](img/printExp_1.png)

- **getApkInfo 获取 apk 信息** <a id="getApkInfo"></a>
  
    ![getApkInfo](img/getApkInfo.png)

- **callFunction 函数调用** <a id="callFunction"></a>
      
     ![callFunction](img/callFunction.png)


- **showAsm 基于frida.Instruction结合unity函数信息的反汇编** <a id="showAsm"></a>
    
    ![showAsm](img/showAsm.png)
    
    ![showAsmSP](img/showAsmSP.png)

- **showMethodInfo / MethodToShow 查看MethodInfo信息（后者多用在findMethod）showAddressInfo alias showMethodInfo(addressToMethod)** <a id="MethodInfo"></a>
    
    ![showMethodInfo](img/showMethodInfo.png)

- **showTypeParent 查看父级类型** <a id="showTypeParent"></a>
    
    ![showTypeParent](img/showTypeParent.png)

- **showComponents 查看挂载在对象上的脚本，建议配合使用lfs，OnPointerClick、printh也有调用** <a id="showComponents"></a>
    
    ![showComponents](img/showComponents.png)

- **B breakPoint 断点函数类** <a id="bp"></a>
  - B ('ClassName') === B(findClass('ClassName')),不会重复添加已添加的Method,不带参数即断点所有常用的方法
  
    ![breakPoint_B](img/breakPoint_B_0.png)
  - BF 等价于原来的 B("filterStr") ,断点包含指定字符串的方法
  
    ![breakPoint_BF](img/breakPoint_BF.png)

  - b ('Method_Pointer') / b('MethodInfo_Pointer')
      
    ![breakPoint_b](img/breakPoint_b_1.png)

  - d / D : d === detachAll and d(ptr) === detach(ptr) / D()  === detachAll + clear list cache
  - bp('filterMethodName') 断点包含 指定的函数名(filterMethodName)  的所有函数

- **n/nn nop Function** <a id="np"></a>
  
  - n / nn : n(ptr) === nop function and nn() === cancel nop function

    ![nop](img/nop.png)

- **breakInline InlineHook** <a id="breakInline"></a>
  
    ![breakInline](img/breakInline.png)
    
- **breakWithArgs 带参数断点** <a id="breakWithArgs"></a>

    ![breakWithArgs](img/breakWithArgs.png)

- **breakWithStack 带堆栈断点** <a id="breakWithStack"></a>
    
    ![breakWithStack](img/breakWithStack.png)

- **dlopen : 提供一个早期的函数hook点** <a id="dlopen"></a>
  
    ![dlopen](img/dlopen.png)

- **watch/watchDisabled MemoryAccessMonitor的简单封装（arm32易崩）** <a id="watch"></a>
  
    ![watch](img/watch.png)

- **StalkerTracePath StalkerTrace封装 分析调用顺序** <a id="StalkerTracePath"></a>
    
    ![StalkerTracePath](img/StalkerTracePath.png)

- **StalkerTraceEvent StalkerTraceEvent 分析事件** <a id="StalkerTraceEvent"></a>
    
    ![StalkerTraceEvent](img/StalkerTraceEvent.png)

- **HookOnPointerClick ：Hook 点击事件** <a id="HookOnPointerClick"></a>
  
    ![HookOnPointerClick](img/HookOnPointerClick.png)

- **HookDebugLog : Hook Debug.Log** <a id="HookDebugLog"></a>
    
    ![HookDebugLog](img/HookDebugLog.png)

- **HookSetActive : Hook SetActive** <a id="HookSetActive"></a>
    
    ![HookSetActive](img/HookSetActive.png)

- **HookPlayerPrefs : Hook PlayerPrefs** <a id="HookPlayerPrefs"></a>
    
    ![HookPlayerPrefs](img/HookPlayerPrefs.png)

- **B_Button : Hook Button** <a id="B_Button"></a>
    
    ![B_Button](img/B_Button.png)

    ![B_Button](img/B_Button_1.png)

- **PrintHierarchy : 打印当前场景的层级结构** <a id="PrintHierarchy"></a>
  - 注意：arm64的地址用双引号包裹起来，arm32直接传递即可
    ![PrintHierarchy](img/PrintHierarchy.png)

- **showArray : 打印Array** <a id="showArray"></a>
    ![showArray](img/showArray.png)

- **listModule (filterName: string) => void** <a id="listModule"></a>
  
    ![listModule](img/listModule.png)

- **listModules (moduleName: string, printItems?: number) => void** <a id="listModules"></a>
  
    ![listModules](img/listModules.png)

- **listThreads (maxCountThreads?: number) => void** <a id="listThreads"></a>
  
    ![listThreads](img/listThreads.png)

- **findExport (exportName: string, moduleName?: string, callback?: (exp: ModuleExportDetails) => void) => void** <a id="findExport"></a>
  
    ![findExport](img/findExport.png)

- **findImport (moduleName: string, importName?: string) => void** <a id="findImport"></a>

    ![findImport](img/findImport.png)

- **lfs 详见 Il2cppHook\agent\bridge\fix\parseFields.ts 需要一个参数实例地址 可以去B()中找** <a id="lfs"></a>

    ![lfs](img/lfs0.png)
    
- **HttpGet** <a id="httpGet"></a>

    ![httpGet](img/httpGet.png)

...

#### Test
- 详见 Il2cppHook\agent\base\dynamic.ts (命令行补全)<a id="dynamic.ts"></a>
  ![dynamic_2](img/dynamic_2.png)
  ![dynamic_3](img/dynamic_3.png)
  ![dynamic_1](img/dynamic_1.png)