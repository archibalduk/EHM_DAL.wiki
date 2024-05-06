EHM DAL was built with Qt 6 and Microsoft Visual C++ 2022. You will need to install the following in order to build your own Qt/C++ applications using EHM DAL:

* [Qt 6](https://www.qt.io/download-open-source) (see [System Requirements](https://github.com/archibalduk/EHM_DAL?tab=readme-ov-file#system-requirements) for the precise version of Qt 6 required) (msvc 2019 build or higher)
* Either [Microsoft Visual Studio 2022](https://visualstudio.microsoft.com/vs/community/) or [Microsoft Visual Studio Build Tools 2022](https://visualstudio.microsoft.com/downloads/?q=build+tools#build-tools-for-visual-studio-2022)

Whether you choose Microsoft Visual Studio 2022 or Microsoft Visual Studio Build Tools 2022 depends on whether you have any intention of using the Visual Studio IDE for separate projects. If not, install the Build Tools instead of Visual Studio as it will take up less hard drive space.

It is marginally easier to install Visual Studio/Build Tools before installing Qt as doing it the other way around may require a [re-scan for kits](https://doc.qt.io/qtcreator/creator-targets.html) in Qt Creator in order to detect Visual Studio/Build Tools.

## Installing Qt
The open-source community edition of Qt and Qt Creator is available for free [here](https://www.qt.io/download-open-source). You will likely need to register for a free account in order to log-in to the installer. The installer will display a list of components which may be selected for installation. The following components should be selected:

- Qt
	- Qt 6.x.x (see [System Requirements](https://github.com/archibalduk/EHM_DAL?tab=readme-ov-file#system-requirements) for the precise version of Qt 6 required) 
		- MSVC 2019 64-bit (not MSVC 2019 64-bit ARM64)
		- Qt Debug Information Files
	- Developer and Designer Tools
		- Qt Creator
		- Qt Creator CDB Debugger Support
		- Debugging Tools for Windows
		- CMake
		- Ninja

<a href="https://user-images.githubusercontent.com/26188572/224773183-350777c5-ebc5-4016-9429-7ecb095bc9cd.PNG"><img src="https://user-images.githubusercontent.com/26188572/224773183-350777c5-ebc5-4016-9429-7ecb095bc9cd.PNG" width="650"></a><br/>
*Example when installing Qt 6.4.2*

## Installing Microsoft Visual Studio 2022
The community edition of Microsoft Visual Studio 2022 is available for free [here](https://visualstudio.microsoft.com/vs/community/). The installer will display a some general categories of components. Select *Desktop development with C++* and then select the following components from the *Included* and *Optional* sections of right-hand list:

- Included
	- C++ core desktop features
- Optional
	- MSVC v***xxx*** - VS 2022 C++ x64/x86 build tools
	- C++ ATL for latest v***xxx*** build tools (x86 & x64)
	- Just-In-Time debugger
	- C++ profiling tools
	- C++ CMake tools for Windows
	- IntelliCode
	- C++ AdressSanitizer
	- Windows 10 SDK or Windows 11 SDK (***xx.x.xxxxx.x***)

***Notes:***
- The text *xxx* etc indicates a version number which will be displayed beside the component. Simply selected the highest version number available in the event there are multiple options (e.g. there is usually a number of SDK versions available);
- Whether the Windows 10 or 11 SDK will be available depends on the edition of your Windows installation. Simply select whichever corresponds with your Windows installation; and
- The above is typically the component selection when installing Visual Studio for C++ but it is probable that some of the components could be omitted if you are simply installing this for use with Qt Creator.

<a href="https://user-images.githubusercontent.com/26188572/224773230-d2cbda2a-b0fd-463f-83d1-ea8dd3734cdc.PNG"><img src="https://user-images.githubusercontent.com/26188572/224773230-d2cbda2a-b0fd-463f-83d1-ea8dd3734cdc.PNG" width="650"></a>

## Installing Microsoft Visual Studio Build Tools 2022
Microsoft Visual Studio Build Tools 2022 is available for free [here](https://visualstudio.microsoft.com/downloads/?q=build+tools#build-tools-for-visual-studio-2022). The installer will display a some general categories of components. Select *Desktop development with C++* and then select the following components from the *Included* and *Optional* sections of right-hand list:

- Included
	- C++ Build Tools core features
	- C++ 2022 Redistributable Update
	- C++ core desktop features
- Optional
	- MSVC vxxx - VS 2022 C++ x64/x86 build tools
	- Windows 10 SDK or Windows 11 SDK (xx.x.xxxxx.x)
	- C++ CMake tools for Windows
	- Testing tools core features - Build Tools
	- C++ AddressSanitizer

<a href="https://user-images.githubusercontent.com/26188572/224773275-3fa18768-0385-4986-bc50-80f6d16b967f.png"><img src="https://user-images.githubusercontent.com/26188572/224773275-3fa18768-0385-4986-bc50-80f6d16b967f.png" width="650"></a>