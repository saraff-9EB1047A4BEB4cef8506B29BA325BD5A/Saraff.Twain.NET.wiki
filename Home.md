# Saraff.Twain.NET
Saraff.Twain.NET is the skillful scanning component which allows you to control work of flatbed scanner, web and digital camera and any other TWAIN device from .NET environment. You can use this library in your programs written in any programming languages compatible with .NET technology.
## Features:
* TWAIN specification 1.x / 2.x compatible
* Programming environments: .NET Framework 2.0 or higher, WPF 3.5 or higher
* Full support for x86 and x64 platforms
* This is a fully-managed .NET library to guarantee the fast working in .NET Framework
* Acquire images from scanners, web or digital cameras and any other TWAIN device
* Data source enumeration and selection
* Control the work of Automatic Document Feeder (ADF) while scanning
* Supports Native, Buffered Memory, Disk File and Memory File image transfer mode
* Set up images acquisition parameters (pixel type, resolution, page size, image layout rectangle, brightness, contrast, etc)
* Retrieve the extended image information from scanner (barcode, patch code info, etc)
* Control advanced capabilities of TWAIN devices (rotation of images, scaling of images, filters of images, paper handling, the patch code detection and etc)
* Save acquired images as BMP, JPEG, PNG, GIF, TIFF files
## Saraff.Twain.NET was tested and has examples of use for:
* Microsoft Visual C# 2005 / 2008 / 2010 / 2015
* Microsoft Visual Basic - VB.NET 2005 / 2008 / 2010 / 2015
## Supported frameworks: 
* **CLR v2.0**: .net 2.0 / 3.0 / 3.5
* **CLR v4.0**: .net 4.0 / 4.5 / 4.6
## System requirements: 
* .NET Framework
## Supported platforms:
* Windows 2000 / XP / 2003 / Vista / 2008 / 7 / 8 / 10, 32-bit / 64-bit
* Linux (was tested on Lubuntu 14.04 LTS x86_32)

[NuGet package](https://www.nuget.org/packages/Saraff.Twain/) is available.

##  Samples:
* [[Saraff.Twain.NET CS Samples | content/Saraff.Twain.Samples.zip]] **(UPDATED. 04.06.2016)** (Simple, Advanced and Console Samples)
* [[Saraff.Twain.NET Vb.net Samples | content/Saraff.Twain.VbSamples.zip]] **(UPDATED. 05.06.2016)** (Simple and Advanced Samples)
* [[Saraff.Twain.NET WPF Samples | content/Saraff.Twain.WpfSamples.zip]] **(UPDATED. 22.10.2016)** (Simple, Advanced and Advanced Async Samples)
* [[Saraff.Twain.NET Multithreading Samples | content/Saraff.Twain.MultithreadingSamples.zip]] **(NEW. 04.12.2016)** (Simple, Advanced and Console Samples)
* [[Saraff.Twain.NET Outproc Samples | content/Saraff.Twain.OutprocSamples.zip]] **(UPDATED. 22.10.2016)** (Simple, Advanced and Advanced Async Samples)
* [[Saraff.Twain.NET Service Samples | content/Saraff.Twain.ServiceSamples.zip]] **(UPDATED. 22.10.2016)** (Simple, Advanced and Advanced Async Samples)
* [[Saraff.Twain.NET Web Samples | content/Saraff.Twain.WebSamples.zip]] **(UPDATED. 05.06.2016)** (IE with AxtiveX control and IE with COM object)
* [[Saraff.Twain.NET Silverlight Samples | content/Saraff.Twain.SilverlightSamples.zip]] **(NEW. 28.02.2016)**
* [[Saraff.Twain.NET UWP Samples (Universal Windows) | content/Saraff.Twain.UwpSamples.zip]] **(NEW. 16.10.2016)**

[[content/Home_saraff_twain_sample2.jpg]]

**Figure 1 - Saraff.Twain.Sample2 on Windows 7**

# TWAIN Specification 
Saraff.Twain.NET implements [TWAIN 2.3 Specification](http://www.twain.org/specification/). Explanation of [specification](http://www.twain.org/specification/) is not the purpose of this project. Here will be explained features of the implementation of TWAIN specification.

# Contents
* Introduction
	* [Elements of TWAIN](Elements-of-TWAIN)
	* [Installation of the Data Source Manager](Installation-of-the-Data-Source-Manager)
	* [Samples](Samples)
* [Minimal implementation](Minimal-implementation)
* Advanced Implementation
	* Capabilities
		* [Strongly typed accessing to a capabilities](Strongly-typed-accessing-to-a-capabilities)
		* [General (not strongly typed) accessing to a capabilities](General-(not-strongly-typed)-accessing-to-a-capabilities)
			* [Capability Containers](Capability-Containers)
			* [Custom capability](Custom-capability)
			* [String values](String-values)
	* [Image Layout](Image-Layout)
	* [Alternative User Interfaces](Alternative-User-Interfaces)
	* [Options for Transferring Data](Options-for-Transferring-Data)
		* [Native Mode Transfer](Native-Mode-Transfer)
			* [Using a IStreamProvider for caching data of acquired image](Using-a-IStreamProvider-for-caching-data-of-acquired-image)
		* [Disk File Mode Transfer](Disk-File-Mode-Transfer)
		* [Buffered Memory Mode Transfer](Buffered-Memory-Mode-Transfer)
		* [Buffered Memory Mode Transfer With File Format](Buffered-Memory-Mode-Transfer-With-File-Format)
	* [Cancel scanning](Cancel-scanning)
	* [Color Information for an Image](Color-Information-for-an-Image)
	* [Image Information and Extended Image Information](Image-Information-and-Extended-Image-Information)
* [Use TWAIN 2.x](Use-TWAIN-2.x)

_If you notice an error, please let me know about it._