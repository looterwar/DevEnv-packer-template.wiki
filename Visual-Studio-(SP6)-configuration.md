#### Installation Media
You should have a copy of the Visual Studio 6.0 on CD or digital copy from MSDN with a valid serial key.

#### Compiling Installers
The template requires a custom Inno setup (Visual Studio 6.0) installer to be compiled. Follow the instructions on the (installer scripts) project site.

#### Required tools
* [Inno Setup](http://www.jrsoftware.org/isinfo.php)
* [Installer Scripts](http://www.planetsourcecode.com/vb/scripts/ShowCode.asp?txtCodeId=74428&lngWId=1)

#### Step by Step
1. Extract Visual Studio 6.0 setup to C:\VS6
2. Install Inno Setup
3. Compile Inno setup using installer scripts
4. Rename output installers to "VB6setup" & "SP6setup"
5. Copy installers into the "vs6" folder in the template directory

#### Common Issues
`ASYCFILT.DLL is missing` - this is because you haven't extracted the contents VS6sp61.cab

`MSSCRIPT.OSX is missing` - copy MSSCRIPT.OCX from C:\Windows\SysWOW64 to the OS\SYSTEM directory where VS6sp61.cab was extracted to.