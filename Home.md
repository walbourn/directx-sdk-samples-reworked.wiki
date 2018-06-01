# DirectX SDK Samples

This repo contains samples that originally shipped in the legacy DirectX SDK. These are all **Windows desktop** applications for Windows Vista Service Pack 2 with the DirectX 11.0 runtime or later.

They have all been cleaned up to build using the Windows 8.x SDK or Windows 10 SDK, and _DO NOT_ require the DirectX SDK to build. Projects for Visual Studio 2015 and 2017 are provided.

* [MSDN](https://msdn.microsoft.com/en-us/library/windows/desktop/ee663275.aspx)
* [Where is the DirectX SDK (2015 Edition)?](https://blogs.msdn.microsoft.com/chuckw/2015/08/05/where-is-the-directx-sdk-2015-edition/)
* [DirectX SDK Samples Catalog](http://blogs.msdn.com/b/chuckw/archive/2013/09/20/directx-sdk-samples-catalog.aspx)
* [The Zombie DirectX SDK](https://blogs.msdn.microsoft.com/chuckw/2015/03/23/the-zombie-directx-sdk/)

# Projects

* ``*_2015`` projects build with Visual Studio 2015 Update 3
* ``*_2015_Win10`` projects build with Visual Studio 2015 Update 3 with Windows Tools 1.4 (14393)
* ``*_2015_Win10`` projects build with Visual Studio 2017 ([15.7 update](https://blogs.msdn.microsoft.com/chuckw/2018/05/07/vs-2017-15-7-update/)) or later with Windows 10 SDK ([17134](https://blogs.msdn.microsoft.com/chuckw/2018/05/02/windows-10-april-2018-update-sdk/))

# Tutorials

## Direct3D11Tutorials

This is the DirectX SDK's Direct3D 11 tutorial series updated to use Visual Studio 2015 and the Windows SDK 8.1 without any dependencies on legacy DirectX SDK content.

See [MSDN Code Gallery](https://code.msdn.microsoft.com/Direct3D-Tutorial-Win32-829979ef)

## Direct3D11TutorialsDXUT

The original Direct3D 10 tutorial series covered Win32 basics in Tutorial01 - Tutorial07, and DXUT in Tutorial08 - Tutorial10. This is Tutorial08 - Tutorial10 updated to use [DXUT for Direct3D 11 framework](http://go.microsoft.com/fwlink/?LinkId=320437) for Windows desktop applications.

See [MSDN Code Gallery](https://code.msdn.microsoft.com/DXUT-Tutorial-Win32-Sample-fe15e440)

## Direct3D11TutorialsFX11

The original Direct3D 10 tutorial series covered Win32 basics in Tutorial01 - Tutorial07, DXUT in Tutorial08 - Tutorial10, and then Effects 10 in Tutorial11 - Tutorial14. This is Tutorial11 - Tutorial14 updated to use the DXUT for Direct3D 11 framework and [Effects 11 library](http://go.microsoft.com/fwlink/p/?LinkId=271568) for Windows desktop applications.

See [MSDN Code Gallery](https://code.msdn.microsoft.com/Effects-Tutorial-Win32-b03b8501)

# Graphics Samples

## AdaptiveTessellationCS40

AdaptiveTessellationCS40 demonstrates some adaptive tessellation techniques implemented using Compute Shader 4.0. You can use the radio buttons in the user interface to switch which tessellation schemes to use and observe how the tessellation pattern changes. The tessellation schemes implemented here are now identical to the triangle patch-based tessellation of Direct3D11 Tessellator Stage. So potentially the technique here could be a fallback solution for future games or other applications that use DirectX 11 hardware tessellation when they are running on devices that support only DirectX 10.x, because Compute Shader 4.0 runs on most DirectX 10.x-capable hardware.

Compute Shader allows more general algorithms to be implemented on the GPU. While the fully featured Compute Shader 5.0 requires Direct3D 11 hardware, a subset of that—Compute Shader 4.x—runs on existing Direct3D 10-compatible hardware, if the driver supports it.

See [MSDN Code Gallery](https://code.msdn.microsoft.com/windowsdesktop/DirectCompute-Graphics-425de5a8)

## BasicCompute11

This sample shows the basic usage of DirectX11 Compute Shader (aka DirectCompute) by implementing array A + array B.

See [MSDN Code Gallery](https://code.msdn.microsoft.com/windowsdesktop/DirectCompute-Basic-Win32-7d5a7408)

## BasicHLSL11

This sample loads a mesh, create vertex and pixel shaders from files, and then uses the shaders to render the mesh.

See [MSDN Code Gallery](https://code.msdn.microsoft.com/Basic-DXUT-Win32-Samples-e59c0682)

## BasicHLSLFX11

This sample loads a mesh, create vertex and pixel shaders from files, and then uses the shaders to render the mesh.

_This is a Direct3D 11 version of the Direct3D 10 BasicHLSL10 sample.  BasicHLSL11 is a version of the same sample that does not make use of Effects 11._

See [MSDN Code Gallery](https://code.msdn.microsoft.com/Effects-11-Win32-Samples-cce82a4d)

## CascadedShadowMaps11

This sample demonstrates the cascaded shadow map (CSM) algorithm. This algorithm also demonstrates several techniques that can be used to make efficient use of the shadow map. 

See [MSDN Code Gallery](https://code.msdn.microsoft.com/Direct3D-Shadow-Win32-2d72a4f2)

## ComputeShaderSort11

This sample demonstrates the basic usage of the DirectX 11 Compute Shader 4.0 feature to implement a bitonic sort algorithm. It also highlights the considerations that must be taken to achieve good performance.

See [MSDN Code Gallery](https://code.msdn.microsoft.com/windowsdesktop/DirectCompute-Basic-Win32-7d5a7408)

## DynamicShaderLinkage11

This Direct3D 11 sample demonstrates use of Shader Model 5 shader interfaces and Direct3D 11 support for linking shader interface methods at runtime.

See [MSDN Code Gallery](https://code.msdn.microsoft.com/windowsdesktop/Dynamic-Shader-Linkage-504eda2d)

## DynamicShaderLinkageFX11

This sample loads a mesh, create vertex and pixel shaders from files, and then uses the shaders to render the mesh.

_This is an Effects 11 version of the Direct3D 11 sample DynamicShaderLinkage11_

See [MSDN Code Gallery](https://code.msdn.microsoft.com/Effects-11-Win32-Samples-cce82a4d)

## EmptyProject11

This sample is a bare-bones DXUT application provided as a convenient starting point for your own Windows desktop Direct3D 11 application. This is the minimum needed to get a DXUT-based application running, but it does nothing but clear the screen to a background color.

See [MSDN Code Gallery](https://code.msdn.microsoft.com/Basic-DXUT-Win32-Samples-e59c0682)

## FixedFuncEMUFX11

This sample attempts to emulate certain aspects of the Direct3D 9 fixed function pipeline in a Direct3D 11 environment.

_This is a Direct3D 11 version of the Direct3D 10 FixedFuncEMU sample._

See [MSDN Code Gallery](https://code.msdn.microsoft.com/Effects-11-Win32-Samples-cce82a4d)

## FluidCS11

This sample illustrates how to implement a simple optimized 2D particle fluid simulation. It uses a technique called Smoothed Particle Hydrodynamics to perform the fluid simulation based on the paper “Particle-Based Fluid Simulation for Interactive Applications” by Matthias Müller. To further optimize the simulation for the GPU, a spatial grid is implemented based on the article “Broad-Phase Collision Detection with CUDA” by Scott Le Grand.

See [MSDN Code Gallery](https://code.msdn.microsoft.com/windowsdesktop/DirectCompute-Graphics-425de5a8)

## HDRToneMappingCS11

HDRToneMappingCS11 shows how to setup and run the compute shader(CS), which is one of the most exciting new features of Direct3D 11. Although the sample only utilizes the CS to implement HDR tone-mapping, the concept should extend easily to other post-processing algorithms, as well as to more general calculations.

See [MSDN Code Gallery](https://code.msdn.microsoft.com/windowsdesktop/DirectCompute-Graphics-425de5a8)

## InstancingFX11

This is the Direct3D 10 Instancing sample updated for Direct3D 11.

See [MSDN Code Gallery](https://code.msdn.microsoft.com/Effects-11-Win32-Samples-cce82a4d)

## MultithreadedRendering11

This is the DirectX SDK's MultithreadedRendering11 sample updated to use Visual Studio 2015 and the Windows SDK 8.1 without any dependencies on legacy DirectX SDK content. 

See [MSDN Code Gallery](https://code.msdn.microsoft.com/Direct3D-Multithreaded-d02193c0)

## NBodyGravityCS11

This is one of the Compute Shader demos shown at GDC09. This sample shows an N-Body particle system implemented using Compute Shader 4.0. Because of benefits brought by Compute Shader, it achieves significantly higher frames per second than the previous NBodyGravity sample under the Direct3D 10 section, which was implemented using Direct3D 10 Pixel Shader and Geometry Shader.

See [MSDN Code Gallery](https://code.msdn.microsoft.com/windowsdesktop/DirectCompute-Graphics-425de5a8)

## OIT11

Demonstrates a technique for achieving order-independent transparency in Direct3D 11.

See [MSDN Code Gallery](https://code.msdn.microsoft.com/windowsdesktop/DirectCompute-Graphics-425de5a8)

## SimpleBezier11

DirectX 11 introduces three new stages to the graphics pipeline: the Hull-Shader Stage, the fixed-function Tessellator Stage, and the Domain-Shader Stage. Together, these stages operate in between the vertex shader and geometry shader to provide the flexibility to implement a variety of different surface representations, including Bezier patches and subdivision surfaces. This sample demonstrates the basic usage of the DirectX 11 tessellation feature to render a simple cubic Bezier patch.

See [MSDN Code Gallery](https://code.msdn.microsoft.com/Direct3D-Tessellation-70afba2c)

## SimpleSample11

This sample can be used as a starting point for your own Windows desktop Direct3D 11 application. This builds on EmptyProject11 by adding a simple status HUD, common controls, and access to the device settings dialog. 

See [MSDN Code Gallery](https://code.msdn.microsoft.com/Basic-DXUT-Win32-Samples-e59c0682)

## SubD11

The SubD11 sample implements the algorithm described in the paper "Approximating Catmull-Clark Subdivision Surfaces with Bicubic Patches" by Charles Loop and Scott Schaefer. This sample is similar to the DirectX SDK SubD10 sample, except that it has been enhanced to take advantage of three new Direct3D 11 pipeline stages: the hull shader, the tessellator, and the domain shader.

See [MSDN Code Gallery](https://code.msdn.microsoft.com/Direct3D-Tessellation-70afba2c)

## VarianceShadows11

VarianceShadows11 demonstrates how to integrate cascaded shadow maps with variance shadow maps.

This sample demonstrates how to use the cascaded shadow map (CSM) algorithm with the variance shadow map (VSM) algorithm. This sample is an extension of the CascadedShadowMaps11 sample. Percentage closer filtering has been removed and variance shadow maps have been added.

See [MSDN Code Gallery](https://code.msdn.microsoft.com/Direct3D-Shadow-Win32-2d72a4f2)

# Math Samples

## Collision

This sample demonstrates DirectXMath using the DirectX Tool Kit and DXUT for Direct3D 11 framework for Windows desktop applications.

See [MSDN Code Gallery](https://code.msdn.microsoft.com/DirectXMath-Win32-Sample-f365b9e5)

# Tools Samples

## BC6HBC7EncoderCS

This sample implements BC6H/BC7 encoding/decoding using DirectCompute 4.0 acceleration. BC6H and BC7 are two new block-compressed texture formats introduced in Direct3D 11 that target much better visual quality than previous BC texture formats.

_Note that this functionality has been integrated into the DirectXTex library._

See [MSDN Code Gallery](https://code.msdn.microsoft.com/BC6HBC7-DirectCompute-35e8884a)

## GDFTrace

The Game Definition File Validator (GDFTrace.exe) utility is a debugging aid for working with Game Definition File Editor (GDF) files for Windows Vista, Windows 7, Windows 8, and Windows 8.1 Preview. It is a command-line tool for validating the XML against the schema, displaying a 'human readiable' summary, and generating validation warnings. It can be used either directly extracting the GDF from the containing EXE/DLL file, or against the 'raw' XML file.

See [MSDN Code Gallery](https://code.msdn.microsoft.com/GDF-Trace-5389d1b4)

# XAudio2 Samples

This is a collection of the DirectX SDK's original XAudio2 samples updated to use Visual Studio 2015 and the Windows SDK 8.1 without any dependencies on legacy DirectX SDK content.

* **XAudio2BasicSound** - This sample demonstrates the XAudio2 API by showing you how to initialize the XAudio2 engine, create a mastering voice, and play sample files.
* **XAudio2AsyncStream** - This sample shows you how to play streaming audio using asynchronous file I/O  and the XAudio2 API. _Note: Originally called "XAudio2BasicStream" in the legacy DirectX SDK._
* **XAudio2Sound3D** - This sample shows you how to use the X3DAudio API with XAudio2 for playing spatialized audio.
* **XAudio2CustomAPO** - This sample shows you how to create and use custom APOs with XAudio2.

Also contains some new samples that weren't in the original DirectX SDK:

* **XAudio2Enumerate** - This sample shows how to enumerate audio devices and initialize an XAudio2 mastering voice for a specific device.
* **XAudio2MFStream** - This samples uses  Media Foundation to decode a media audio file (which could be compressed with any number of codecs) and streams it through an XAudio2 voice. This technique is most useful for XAudio 2.8 on Windows 8.x which only supports PCM and ADPCM, and not more aggressive lossy compressed schemes which are supported by Media Foundation..
* **XAudio2WaveBank** - This sample shows how to play in-memory audio using an XACT-style wave bank.

Also contains a **Common** folder
* `WAVFileReader.h/.cpp` module which can be used to load a .WAV file for playback with XAudio2. It optionally returns loop-point information as well as supporting the standard PCM, MS-ADPCM, and WAVEFORMATEXTENSIBLE formats supported by XAudio2. 
* `WaveBankReader.h/.cpp` module which is used by the XAudio2AsyncStream and XAudio2WaveBank samples. It is used to parse XACT3-style wave banks. 

* The **XBWTool** command-line tool is a simple way to build XACT-style wave banks without using the legacy DirectX SDK's XACT tool or XACTBLD command-line tool. It can be used to build .xwb files suitable for both the XAudio2AsyncStream or XAudio2WaveBank samples, and are binary compatible with the XACT3 DirectX SDK (June 2010) wave bank format. This tool cannot generate XACT sound banks. 

See [MSDN Code Gallery](https://code.msdn.microsoft.com/XAudio2-Win32-Samples-024b3933)

_Note: The `XAudio2Samples_201x` projects build using XAudio 2.8 which requires Windows 8 or later. The `XAudio2Samples_201x_DXSDK` projects build using XAudio 2.7 which requires the legacy DirectX SDK. See [this post](http://blogs.msdn.com/b/chuckw/archive/2012/04/02/xaudio2-and-windows-8-consumer-preview.aspx). The ``XAudio2Samples_2015_Win10`` projects build using XAudio 2.9 which requires the Windows 10 SDK. See [this post](http://blogs.msdn.com/b/chuckw/archive/2015/07/30/windows-10-sdk-rtm.aspx)._

# XInput Samples

This is a collection of the DirectX SDK's original XInput samples updated to use Visual Studio 2015 and the Windows SDK 8.1 without any dependencies on legacy DirectX SDK content.

* **RumbleController** - This sample demonstrates XInput's force-feedback rumble API, XInputSetState. This API is available in all versions of XInput.
* **SimpleController** - This sample demonstrates XInput's most basic API, XInputGetState. This API is available in all versions of XInput.

See [MSDN Code Gallery](https://code.msdn.microsoft.com/XInput-Win32-Samples-cc25ce24)

_Note: The `XInputSamples_201x` projects build using XInput 1.4 which requires Windows 8 or later and XInput 9.1.0 which works on Windows Vista or later. The `XInputSamples_201x_DXSDK` projects build using XInput 1.3 which requires the legacy DirectX SDK. See [this post](http://blogs.msdn.com/b/chuckw/archive/2012/04/26/xinput-and-windows-8-consumer-preview.aspx)._

# DirectInput Samples

These are the original DirectX SDK Windows desktop samples for the legacy  DirectInput API updated to build with Visual Studio 2015 without using the DirectX SDK.

* **Joystick** - The Joystick sample program obtains and displays joystick data.
* **FFConst** - The FFConst sample program applies raw forces to a force-feedback input device, illustrating how a simulator-type application can use force feedback to generate forces computed by a physics engine.
* **CustomFormat** - This sample illustrates the use of a custom data format.

See [MSDN Code Gallery](https://code.msdn.microsoft.com/DirectInput-Samples-8ac6f5e3)

# Miscellaneous Samples

## CoreDetection

This is the DirectX SDK's CoreDetection Windows desktop sample updated to eliminate all dependencies on legacy DirectX SDK content.

This sample also works around some known issues with the `GetLogicalProcessorInformation` API. See [KB932370](https://support.microsoft.com/en-us/kb/932370/).

See the [Coding For Multiple Cores on Xbox 360 and Microsoft Windows](https://msdn.microsoft.com/en-us/library/windows/desktop/ee416321.aspx) article for more information. 

See [MSDN Code Gallery](https://code.msdn.microsoft.com/Core-Detection-Sample-7afd28f0)

## VideoMemory

This is the DirectX SDK's VideoMemory sample updated to use Visual Studio 2015 and the Windows SDK 8.1 without any dependencies on legacy DirectX SDK content.

See [MSDN Code Gallery](https://code.msdn.microsoft.com/DirectX-Video-Memory-ee7d8319)

# InstallHelpers

## D3D11InstallHelper

The D3D11InstallHelper sample is designed to simplify detection of the Direct3D 11 API, automatically install the system update if applicable to an end-user's computer, and to provide appropriate messages to the end-user on manual procedure if a newer Service Pack is required.

See [MSDN Code Gallery](https://code.msdn.microsoft.com/Direct3D-11-Install-Helper-3044575e)

## FirewallInstallHelper

The FirewallInstallHelper is a sample DLL that can be called from an installer to register an application with the Windows Firewall exception list.

See [MSDN Code Gallery](https://code.msdn.microsoft.com/Windows-Firewall-Install-c87391b9)

## GameuxInstallHelper

The GameuxInstallHelper is a DLL for use with install/setup programs to handle registration of Game Definition Files (GDF) with Windows Vista, Windows 7, and Windows 8 desktop games. For Windows 7 and Windows 8, the utility registers the GDFv2 schema data file using IGameExplorer2. For Windows Vista, the utility handles the additional manual steps required for registering a GDFv2 schema data file using the IGameExplorer interface.

See [MSDN Code Gallery](https://code.msdn.microsoft.com/GameuxInstallHelper-6a9335ca)