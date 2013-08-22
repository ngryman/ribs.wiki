## Windows

### Prerequisites

- download **cmake**: http://www.cmake.org/files/v2.8/cmake-2.8.11.2-win32-x86.exe
- download **nasm**: http://sourceforge.net/projects/nasm/files/latest/download
- `svn co svn://svn.code.sf.net/p/libjpeg-turbo/code/tags/1.3.0 libjpeg-turbo`

### Build

```bash
cd {build_directory}
cmake -G "NMake Makefiles" -DCMAKE_BUILD_TYPE=Release {source_directory}
nmake
```

Source: https://github.com/aumuell/libjpeg-turbo/blob/master/BUILDING.txt