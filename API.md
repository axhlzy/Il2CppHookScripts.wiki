#### Contents
  1. Commonly used functions
     * [i() == list_images : 列出所有的 Images](#list_images)
     * [c() == list_classes : 列出所有的 Classes](#list_classes)
     * [m() == list_methods : 列出所有的 Methods](#list_methods)
     * [f() == list_fields : 列出所有的 Fields](#list_fields)
     * ~~[findClass(className) : 查找类,一般配合 m() 使用 , m(findClass('className')) === m('className')](#findClass)~~ 
     * [findClasses(className) : 查找类通常用这个,而不是上面的findclass](#findClasses)
     * ~~[findMethod / find_method : 根据类名查找相关的函数](#findMethod)~~
     * [findMethods : 根据类名查找相关的函数](#findMethods)
     * [printExp : 查找名称为参数的函数,比较慢，但是方便](#printExp)
     * [getApkInfo : 获取 apk 信息](#getApkInfo)
     * [callFunction : 函数调用](#callFunction)
     * [showAsm : 基于frida.Instruction结合unity函数信息的反汇编](#showAsm)
     * [showMethodInfo / MethodToShow : 查看MethodInfo信息（后者多用在findMethod）](#MethodInfo)
     * [showTypeParent : 查看上级类型，参数为实例指针](#showTypeParent)
     * [showComponents : 查看挂载的脚本](#showComponents)
  2. Breakpoint common functions
     * [B : breakPoint 断点函数类 / b : 断点指定的一个函数](#bp)
     * [BF : 按照方法名过滤函数并下断点 : 断点指定的一个函数](#bf)
     * [n/nn : nop 指定的一个函数](#np)
     * [A : Interpreter.attach](#attach)
     * [breakInline : InlineHook](#breakInline)
     * [breakWithArgs : 带参数断点](#breakWithArgs)
     * [breakWithStack : 带堆栈断点](#breakWithStack)
     * [dlopen.ts : 提供早期函数hook位置的回调](#dlopen)
     * [watch/watchDisabled : MemoryAccessMonitor的简单封装（arm32易崩）](#watch)
     * ~~[StalkerTracePath : StalkerTrace封装,分析调用顺序](#StalkerTracePath)~~
     * ~~[StalkerTraceEvent : StalkerTraceEvent,分析事件](#StalkerTraceEvent)~~
  3. Encapsulation of common function Hook
     * [HookOnPointerClick ：Hook 点击事件](#HookOnPointerClick)
     * [HookDebugLog : Hook Debug.Log](#HookDebugLog)
     * [HookSetActive : Hook SetActive](#HookSetActive)
     * [HookPlayerPrefs : Hook PlayerPrefs](#HookPlayerPrefs)
     * [HookSendMessage : Hook UnityPlayer.UnitySendMessage / libunity.so->UnitySendMessage](#HookSendMessage)
     * [B_Button : HookOnPointerClick to get actions](#B_Button)
     * [B_Text : hook common text functions](#B_Text)
     * [PrintHierarchy/PrintHierarchyWithComponents : 打印当前场景的层级结构](#PrintHierarchy)
     * [showArray : 打印Array](#showArray)
     * ...
  4. About Module/Thread
     * [listModule : (filterName?: string) => void](#listModule)
     * [listModules : (moduleName: string, printItems?: number) => void](#listModules)
     * [listThreads : (maxCountThreads?: number) => void](#listThreads)
     * [attachCurrentThread : Il2Cpp.Api._threadCurrent()](#attachCurrentThread)
     * [findExport : (exportName: string, moduleName?: string, callback?: (exp: ModuleExportDetails) => void) => void](#findExport)
     * [findImport : (moduleName: string, importName?: string) => void](#findImport)
  5. lf series（list fields ... ）
     * [lfs => Il2cppHook\agent\bridge\fix\parseFields.ts](#lfs)
     * ...
  6. Others
     * ~~[get = httpGet / post = httpPost : get/post请求，不需要时注释减小体积](#httpGet)~~
     * [dumpSo](#dumpSo)
     * [dumpMem](#dumpMem )
     * [iterClassLoader iterClassLoader(it=>{LOGD(it)})](#iterClassLoader)
     * [HookJavaLog / HookMotionEvent / findJavaClass : findJavaClass("dalvik.system.DexClassLoader")]
     * [allocCStr / allocUStr / allocVector / alloc / alloc : 分配字符串，分配内存]
     * [system/systemSU : 执行cmd命令]
     * [Toast : 弹出Toast]
     * [clear : 清屏]
  

--- 
#### Examples

- **i() == list_images 不带参数即列出所有的 Images** <a id="list_images"></a>
  
    ![list_images](https://user-images.githubusercontent.com/20512058/236656580-1cc92a86-2b7a-4028-9a53-c67780b43395.png)

- **c() == list_classes 列出所有的类 list_classes(ptr/strFilter)** <a id="list_classes"></a>
  
    ![list_classes](https://user-images.githubusercontent.com/20512058/236656600-1466a93d-0c45-4cff-a498-35a861a0cd92.png)

- **m() == list_methods 列出所有的方法** <a id="list_methods"></a>
  
    ![list_methods](https://user-images.githubusercontent.com/20512058/236656622-e680f54d-c3f1-4fff-a393-77ea0412b3f7.png)

- **f() == list_fields 列出所有的字段** <a id="list_fields"></a>

    ![list_fields](https://user-images.githubusercontent.com/20512058/236656632-bc2dd327-f22c-4136-9637-ff43b07052b4.png)

- **findClass(className) 查找类,一般配合m()使用  m(findClass('className')) === m('className')** <a id="findClass"></a>
  
    ![findClass](https://user-images.githubusercontent.com/20512058/236656645-94e7bed9-c51c-4eec-a3be-0c53a3c26eda.png)

- **findClasses(className) 查找类 <a id="findClasses"></a>
  
    ![findClasses](https://github.com/axhlzy/Il2CppHookScripts/assets/20512058/f5d2dc34-c628-4be4-b437-a9960654a752)

- **findMethod 新版 / find_method 旧版** <a id="findMethod"></a>

    ![findMethod](https://user-images.githubusercontent.com/20512058/236656654-d2da8169-5119-4174-a3ab-f20d7e0f7b65.png)


- **findMethods** <a id="findMethods"></a>

    ![findMethods](https://github.com/axhlzy/Il2CppHookScripts/assets/20512058/212354e8-214a-481a-b4d6-5026044cd277)


- **printExp 作为findMethods的补充版，方便查找函数** <a id="printExp"></a>
    - 第一个参数是查找的函数名

    ![printExp_0](https://github.com/axhlzy/Il2CppHookScripts/assets/20512058/6b3c4369-6a16-47b5-a8a6-0711bdfbd1e6)

    - 第二个参数标识是否全局查找（默认(false)在常用的函数中查找，因为是遍历，这样可以有效提高查找速度）

    ![printExp_1](https://user-images.githubusercontent.com/20512058/236656673-65ef7d5d-4173-47db-8a37-f9b8f2c7d74d.png)

- **getApkInfo 获取 apk 信息** <a id="getApkInfo"></a>
  
    ![getApkInfo()](https://user-images.githubusercontent.com/20512058/236656682-d8ea973b-f7ca-47c6-868f-7ddf85974fed.png)

- **callFunction 函数调用** <a id="callFunction"></a>
      
    ![callFunction](https://user-images.githubusercontent.com/20512058/236656689-eef6c0bf-8200-4f27-a191-5387030f320e.png)

- **showAsm 基于frida.Instruction结合unity函数信息的反汇编** <a id="showAsm"></a>
    
    ![showAsm](https://user-images.githubusercontent.com/20512058/236656695-32d7c273-e445-49a8-be0c-9434f2bc78ab.png)

    ![showAsmSP](https://user-images.githubusercontent.com/20512058/236656699-cb29554b-6926-403e-a45b-159a9407e3d3.png)

- **showMethodInfo / MethodToShow 查看MethodInfo信息（后者多用在findMethod）showAddressInfo alias showMethodInfo(addressToMethod)** <a id="MethodInfo"></a>

    ![showMethodInfo](https://user-images.githubusercontent.com/20512058/236656708-84116cb4-2690-43a9-8a65-dd44a181379d.png)

- **showTypeParent 查看父级类型** <a id="showTypeParent"></a>
    
    ![showTypeParent](https://user-images.githubusercontent.com/20512058/236656714-36d19034-279d-4420-80a0-f79046f940c9.png)

- **showComponents 查看挂载在对象上的脚本，建议配合使用lfs，OnPointerClick、printh也有调用** <a id="showComponents"></a>

    ![showComponents](https://user-images.githubusercontent.com/20512058/236656718-036cd5ea-de33-488a-b526-4ee133c0d400.png)

- **B breakPoint 断点函数类** <a id="bp"></a>

  > B ('ClassName') === B(findClass('ClassName')),不会重复添加已添加的Method,不带参数即断点所有常用的方法

    ![breakPoint_B_0](https://user-images.githubusercontent.com/20512058/236656721-b3a7a959-d360-4532-89d6-cb8f2e3eea89.png)

  > BF 等价于原来的 B("filterStr") 断点包含(include)指定字符串的方法 / BFA("filterStr"): 指定类 <a id="bf"></a>

    ![breakPoint_BF](https://user-images.githubusercontent.com/20512058/236656729-6a3225b8-cc8d-48f7-a867-7c4eed83b3c1.png)

  > b ('Method_Pointer') / b('MethodInfo_Pointer')

    ![breakPoint_b_1](https://user-images.githubusercontent.com/20512058/236656733-64d611d9-2f83-406e-9d85-f0f7c483e514.png)

  > d / D : d === detachAll and d(ptr) === detach(ptr) / D()  === detachAll + clear list cache

  > bp('filterMethodName') 断点包含 指定的函数名(filterMethodName)  的所有函数

- **n/nn nop Function** <a id="np"></a>
  
  > n / nn : n(ptr) === nop function and nn() === cancel nop function

    ![nop](https://user-images.githubusercontent.com/20512058/236656742-d899d38e-d147-461c-a283-b7367c0467ff.png)

- **Attach Address** <a id="attach"></a>

    ![attach](https://github.com/axhlzy/Il2CppHookScripts/assets/20512058/e6633891-70dd-47f7-a82f-50a6a9a77dc8)

- **breakInline InlineHook** <a id="breakInline"></a>
  
    ![breakInline](https://user-images.githubusercontent.com/20512058/236656748-0f9929d3-62de-4088-b93d-659040089e6e.png)
    
- **breakWithArgs 带参数断点** <a id="breakWithArgs"></a>

    ![breakWithArgs](https://user-images.githubusercontent.com/20512058/236656751-79f344bb-501b-4f20-90c2-b6b372f82db7.png)

- **breakWithStack 带堆栈断点(补充了对il2cpp函数名及其偏移的解析)** <a id="breakWithStack"></a>
    
    ![breakWithStack ](https://github.com/axhlzy/Il2CppHookScripts/assets/20512058/6802bdba-6cb2-452a-a7a1-34d608680360)

- **dlopen : 提供一个早期的函数hook点** <a id="dlopen"></a>
  
    ![dlopen](https://user-images.githubusercontent.com/20512058/236656761-00a4803c-c8d9-484c-9426-c8f02e6b0a70.png)

- **watch/watchDisabled MemoryAccessMonitor的简单封装（arm32易崩）** <a id="watch"></a>
  
    ![watch](https://user-images.githubusercontent.com/20512058/236656768-a653a7ac-2d9c-46ed-bff2-f1e408e489a7.png)

- **StalkerTracePath StalkerTrace封装 分析调用顺序** <a id="StalkerTracePath"></a>
    
    ![StalkerTracePath](https://user-images.githubusercontent.com/20512058/236656770-f7d3937e-a60c-4700-a508-b47738ef5b0f.png)

- **StalkerTraceEvent StalkerTraceEvent 分析事件** <a id="StalkerTraceEvent"></a>

    ![StalkerTraceEvent](https://user-images.githubusercontent.com/20512058/236656779-e36def6c-eeda-4895-92c0-2e87644dd729.png)

- **HookOnPointerClick ：Hook 点击事件** <a id="HookOnPointerClick"></a>
  
    ![HookOnPointerClick](https://user-images.githubusercontent.com/20512058/236656785-1bc17703-5df8-4bda-a0aa-dd987aaf8381.png)

- **HookDebugLog : Hook Debug.Log** <a id="HookDebugLog"></a>

    ![HookDebugLog](https://user-images.githubusercontent.com/20512058/236656799-e7e69a83-0a29-4c45-83c0-c802f026e9d4.png)

- **HookSetActive : Hook SetActive** <a id="HookSetActive"></a>

    ![HookSetActive](https://user-images.githubusercontent.com/20512058/236656806-20fa8bfc-4063-4c0e-b46c-3aa78bcd0261.png)

- **HookPlayerPrefs : Hook PlayerPrefs** <a id="HookPlayerPrefs"></a>
    
    ![HookPlayerPrefs](https://user-images.githubusercontent.com/20512058/236656816-83577b03-2c6f-4ef6-b4cf-b74176d02445.png)

- **HookSendMessage: Hook HookSendMessage** <a id="HookSendMessage"></a>
    
    ![HookSendMessage](https://user-images.githubusercontent.com/20512058/236657403-46f047ae-358c-4863-ba79-9f5e98a23be1.png)

- **B_Button : Hook Button** <a id="B_Button"></a>
    
    ![B_Button](https://user-images.githubusercontent.com/20512058/236656834-cb17f00b-9295-4e61-ad4e-52cb47b459e1.png)

    ![B_Button_1](https://user-images.githubusercontent.com/20512058/236656836-5fd2c23d-234a-448e-be2a-0b3fca20d017.png)

- **B_Text : 常用的一些text函数hook** <a id="B_Text"></a>

    ![B_Text](https://user-images.githubusercontent.com/20512058/236657318-7535b36c-d512-495a-a7ed-020b92101b4a.png)

- **PrintHierarchy : 打印当前场景的层级结构** <a id="PrintHierarchy"></a>

  > 注意：arm64的地址用双引号包裹起来，arm32直接传递即可

    ![PrintHierarchy](https://user-images.githubusercontent.com/20512058/236656958-7222638b-0dbb-48a5-834f-3c272b63e5d5.png)

- **showArray : 打印Array** <a id="showArray"></a>
    
    ![showArray](https://user-images.githubusercontent.com/20512058/236656968-d9cd2bd3-4be1-479f-a5f4-8da42aa230df.png)

- **listModule (filterName: string) => void** <a id="listModule"></a>
  
    ![listModule](https://user-images.githubusercontent.com/20512058/236656983-3cf197d2-2e8e-4de9-ad18-b1820826c380.png)

- **listModules (moduleName: string, printItems?: number) => void** <a id="listModules"></a>
  
    ![listModules](https://user-images.githubusercontent.com/20512058/236656990-695c74d1-289b-4476-9889-92934b1801fe.png)

- **listThreads (maxCountThreads?: number) => void** <a id="listThreads"></a>
  
    ![listThreads](https://user-images.githubusercontent.com/20512058/236657025-7edbfa99-8ae0-45ad-be80-94d44ba31b22.png)

- **findExport (exportName: string, moduleName?: string, callback?: (exp: ModuleExportDetails) => void) => void** <a id="findExport"></a>
  
    ![findExport](https://user-images.githubusercontent.com/20512058/236657034-9987438c-2cf3-4f28-b899-1f9808c733a7.png)

- **findImport (moduleName: string, importName?: string) => void** <a id="findImport"></a>

    ![findImport](https://user-images.githubusercontent.com/20512058/236657038-9afc0706-49e4-41a3-8cb6-322a77bc9c89.png)

- **lfs 详见 Il2cppHook\agent\bridge\fix\parseFields.ts 需要一个参数实例地址 可以去B()中找** <a id="lfs"></a>
  
    ![lfs0](https://user-images.githubusercontent.com/20512058/236657045-ad9c872a-521a-4554-b265-83cb81cdeafe.png)
    
- **HttpGet** <a id="httpGet"></a>

    ![httpGet](https://user-images.githubusercontent.com/20512058/236657051-03fb5244-72d9-4bd4-ba96-903eb11184af.png)
    
- **dumpSo 内存中dump指定so** <a id="dumpSo"></a>

    ![dumpSo](https://github.com/axhlzy/Il2CppHookScripts/assets/20512058/15682d23-fae2-42a4-87d5-aad22fa5c49c.png)

- **dumpMem 内存中dump指定部分内存（args[0]:start ptr, args[1]:length）** <a id="dumpMem"></a>

    ![dumpMem](https://github.com/axhlzy/Il2CppHookScripts/assets/20512058/25f0157f-d870-46f0-b68e-23310d858f80.png)

- **iterClassLoader 回调函数 参数是classloader）** <a id="iterClassLoader"></a>

    ![iterClassLoader](https://github.com/axhlzy/Il2CppHookScripts/assets/20512058/109d2658-7432-419a-98ce-ac34a5026448)

- **QBDI** <a id="QBDI"></a>

    ![QBDI_0](https://github.com/axhlzy/Il2CppHookScripts/assets/20512058/28b23f48-b785-49e3-bede-c685141d53a2)
    ![QBDI_1](https://github.com/axhlzy/Il2CppHookScripts/assets/20512058/95c0483b-b8f4-4cdc-a62a-6bd0ec9635b4)

...

#### Experimental feature
- 详见 Il2cppHook\agent\base\dynamic.ts (命令行补全)<a id="dynamic.ts"></a>
    ![dynamic_1](https://user-images.githubusercontent.com/20512058/236657061-f776b50b-3ab1-4218-8365-3a17425bad7c.png)
    ![dynamic_2](https://user-images.githubusercontent.com/20512058/236657064-47d93aff-1b98-4da8-b78f-885149d47d30.png)
    ![dynamic_3](https://user-images.githubusercontent.com/20512058/236657065-54592634-74c9-4a92-a22f-409fc624e32a.png)
