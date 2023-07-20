First of all, you need to choose required loader for executable image or write your own.
There is 3 predefined loaders witch will help to load image from file system ([StreamLoader](//github.com/DKorablin/FileReader.Shared/blob/master/ImageLoader/StreamLoader.cs)), from memory ([MemoryLoader](//github.com/DKorablin/FileReader.Shared/blob/master/ImageLoader/MemoryLoader.cs)) or by Win32 API Function LoadLibrary ([Win32Loader](//github.com/DKorablin/FileReader.Shared/blob/master/ImageLoader/Win32Loader.cs)) handle.
Also, there is one loader for testing purposes ([LookupLoader](//github.com/DKorablin/FileReader.Shared/blob/master/ImageLoader/LookupLoader.cs)).
This loader is used for check how much read operations are made while reading the image.

Each loader must be inherit from the interface [IImageLoader](//github.com/DKorablin/FileReader.Shared/blob/master/ImageLoader/IImageLoader.cs).
For example this is how load library from a file system:

    String dll = @"%WINDIR%\System32\kernel32.dll";
    using(PEFile info = new PEFile(dll, StreamLoader.FromFile(dll)))
    {
    }

Also we can open file from memory:

    Byte[] dll = File.ReadAllBytes(@"%WINDIR%\System32\kernel32.dll");
    using(PEFile info = new PEFile(dll, new StreamLoader(new MemoryStream(dll)))
    {
    }

Sometimes executable files can be packed and unpacked only in memory.
In that case I've implemented [Win32Loader](//github.com/DKorablin/FileReader.Shared/blob/master/ImageLoader/Win32Loader.cs) to load executable inside current process using Win32 function [LoadLibrary](https://learn.microsoft.com/en-us/windows/win32/api/libloaderapi/nf-libloaderapi-loadlibraryw).
When library is loaded inside current process it will be unpacked and all RVA will be changed to VA.

**Warning:** Executable loaded with this method can execute logic inside you process. Check for viruses or other unwanted behavior.

    String dll = @"%WINDIR%\System32\kernel32.dll";
    using(PEFile info = new PEFile(dll, Win32Loader.FromFile(dll)))
    {
    }

One of the main goal of this reader was to limit read operations inside of reader component and try to limit this operations inside client applications. That's why I've created test loader [LookupLoader](//github.com/DKorablin/FileReader.Shared/blob/master/ImageLoader/LookupLoader.cs) that is inherited from StreamLoader.

This loader on Dispose will create separate file near executable with the name: {ExecutableName}[{Index}].log
And will contains count for each byte how many times it was read.

    String dll = @"C:\Temp\SomeProcess.exe";
    using(PEFile info = new PEFile(dll, new LookupLoader(dll)){
        if(info.Header.IsValid)
        {
        }
    String dllDetailsLocation = @"C:\Temp\SomeProcess.log";