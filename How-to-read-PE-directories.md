After you choose suitable loader you can open PE file and after check header for validation you can read all sections and directories.
By default any PE/PE+ file can contain limited number of directories [IMAGE_DIRECTORY_ENTRY](//github.com/DKorablin/PEReader/blob/master/PEReader/WinNT.cs#L307):
1. [EXPORT](#export-directory) - Here lies table of names and address to all public native functions created in this executable.
They can be invoked by [GetProcAddress](https://learn.microsoft.com/en-us/windows/win32/api/libloaderapi/nf-libloaderapi-getprocaddress) function. For example shell32.dll contains functions like DragQueryFile, ShellExecute etc.
2. [IMPORT](#import-directory) - This directory contains table of links to other executables and public functions that are require to correct use of current file. Here lies main reason of DllHell problem, because this directory contains only file and function name. For example for .NET Framework executables here will be stored link to function __CorDllMain_ from _mscoreee.dll_ library.
3. [RESOURCE](#resource-directory) - This directory contains native PE resources in folder structures. Mostly all new PE files contains RT_MANIFEST and RT_VERSION folders. If executable is a [Desktop App](https://learn.microsoft.com/en-us/windows/win32/menurc/resource-types) then there can be more sections like RT_BITMAP, RT_ICON, RT_ACCELERATOR, RT_DIALOG etc.
5. [CERTIFICATE](#certificate-directory) - If current executable is strongly signed then this section will contain public certificate that was used to validate signed executable.
7. [DEBUG](#debug-directory) - This directory contains precompiled debug information that is used for debugging purposes and to simplify memory dump reading
14. [DELAY_IMPORT](#delay-import) - This is additional directory for import directory but unlike IMPORT directory referenced libraries will be resolved on a first call
15. **CLR_HEADER** (COMHEADER) - This directory contains all .NET CLI metadata

Before we will start to read contents of each any directory we need to check that file is valid PE/PE+ file.
But before loading file to reader you need to check that supplied files is not empty length and you have access to this file.
For this purpose, the property IsValid is used:

    String dll = @"%WINDIR%\System32\kernel32.dll";
    using(PEFile file = new PEFile(dll, StreamLoader.FromFile(dll)))
        if(file.Header.IsValid)
        {
            if(file.Resource.IsEmpty == false)
            {//Native resource directory
            }

            if(file.ComDescriptor != null)
            {//Reading .NET Framework & .NET Core directory
            }

            if(file.Import == false)
            {//Get all Imported functions from this PE file
            }

            if(file.Export.IsEmpty == false)
            {//Get all exported functions from PE file
            }
        }

# Export Directory

# Import Directory

# Resource Directory

# Exception Directory

# Certificate Directory

# Debug Directory

# Delay Import Directory

