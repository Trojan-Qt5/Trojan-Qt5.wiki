# Compile Trojan-Qt5 Manually

### 0.Requirement
- Windows, macOS, Linux
- c++ compiler(cl, clang, gcc)
- Qt 5.13.0(32 bit) +
- Cmake
- Clone this repo fully!!!
```
git clone --recursive https://github.com/TheWanderingCoel/Trojan-Qt5.git
```
- QHttpServer(follow the instruction below to install)
```
cd 3rd/qthttpserver
qmake
make -j$(nproc) // nmake on Windows
make install // nmake install on Windows
cd ../..
```
- Yaml-CPP(follow the instruction below to install)
```
cd 3rd/yaml-cpp
cmake . // cmake -G "Visual Studio 16 2019" -A Win32 . on Windows
make -j$(nproc) // msbuild YAML_CPP.sln /p:Configuration=Release /p:Platform="Win32" on Windows
cd ../..
```

### 1.Windows
- 1. Initialize the Environment
```
C:\"Program Files (x86)"\"Microsoft Visual Studio"\2019\Community\VC\Auxiliary\Build\vcvarsall.bat x86
```
- 2. Clone Libraries
```
git clone https://github.com/TheWanderingCoel/Trojan-Qt5-Libraries.git C:\TQLibraries
```
- 3. Install Boost Library Manually
```
curl -Lo boost_1_72_0-msvc-14.2-32.exe https://sourceforge.net/projects/boost/files/boost-binaries/1.72.0/boost_1_72_0-msvc-14.2-32.exe/download
powershell ".\\boost_1_72_0-msvc-14.2-32.exe /SILENT /SP- /SUPPRESSMSGBOXES /DIR='C:\TQLibraries\boost_1_72_0'"
```
- 4. Run Build
```
mkdir build && cd build
qmake ..
nmake
```

### 2.macOS
- 1. Install HomeBrew
```
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
- 2. Install Dependencies
```
brew install zbar qrencode boost openssl@1.1 zlib pcre
```
- 3. Run Build
```
mkdir build && cd build
qmake ..
make -j$(nproc)
```

### 3.Linux

- 1. Install Dependencies
```
sudo apt-get install libgl-dev git build-essential g++ python-dev autotools-dev libicu-dev libbz2-dev checkinstall zlib1g-dev -y
```
- 2. Compile Dependencies
```
sudo bash scripts/linux_compile.sh
```
- 3. Configure Privoxy
```
cd src/privoxy
autoheader && autoconf && ./configure
cd ../..
```
- 4. Run Build
```
mkdir build && cd build
qmake ..
make -j$(nproc)
```