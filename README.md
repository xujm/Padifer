Developers are currently organizing the code, preparing to upload it.

## directory structure

```
padifer/
├─ CMakeLists.txt          # 构建入口（唯一真源：源文件列表、链接库、测试目标）
├─ CMakePresets.json       # VS 使用的预设（含 VSLANG=1033 修复）
├─ build.bat               # 一键生成 .sln 并编译 Release
├─ .gitattributes          # 换行符/二进制类型统一规则
├─ src/
│  ├─ app/
│  │  ├─ main.cpp          # Win32 窗口、菜单、命令分发、快捷键、系统集成、全屏、窗口记忆
│  │  ├─ commands.h        # 命令号单一来源（只许末尾追加，值会进 settings.ini）
│  │  ├─ view.cpp/.h       # 页面布局、滚动、缩放、位图缓存、选择、D2D 绘制
│  │  ├─ renderer.cpp/.h   # 后台渲染线程 + 任务去重 + 缩略图缓存
│  │  ├─ toolbar.cpp/.h    # 工具栏布局、命中、拖动排序、锁定、D2D 文本域
│  │  ├─ toolcustomize.*   # 自定义工具栏对话框
│  │  ├─ prefs.cpp/.h      # 首选项对话框
│  │  ├─ favorites.cpp/.h  # 书签（页）与收藏夹（文件）
│  │  ├─ handcursor.cpp/.h # 手形/选择工具曲边光标
│  │  ├─ win_compat.h      # Win7 兼容层（DPI 动态探测）
│  │  ├─ hand_shape.h      # 手形轮廓点集（图标与光标共用）
│  │  └─ png_data.h        # 内嵌 PNG（图标资源）
│  └─ core/
│     ├─ pdf_engine.cpp/.h # PDFium 动态绑定（LoadLibrary，无链接期依赖）
│     ├─ i18n.cpp/.h       # 多语言（exe 内置英文兜底 + lang/*.txt 外部语言包）
│     ├─ state.cpp/.h      # 设置、每文档阅读状态、最近打开、数据目录
│     └─ bookmarks.cpp/.h  # 书签持久化
├─ lang/                   # 语言包 <tag>.txt（UTF-8 键值，构建时复制到输出目录）
├─ resources/              # 图标、logo、.rc
├─ tests/                  # 4 个冒烟/回归程序 + samples
├─ third/pdfium/           # PDFium 159（include + bin/x64/pdfium.dll + LICENSE）
├─ docs/                   # 设计文档
└─ mydoc/                  # 网站素材（logo 等）
```

---
