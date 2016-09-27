First of all, you need ro choose required loader for executable image or write your own.
There is 3 predefined loaders whitch will help to load image from file system ([StreamLoader](//github.com/DKorablin/PEReader/blob/master/PEReader/ImageLoader/StreamLoader.cs)), from memory ([MemoryLoader](//github.com/DKorablin/PEReader/blob/master/PEReader/ImageLoader/MemoryLoader.cs)) or from HMODULE ([Win32Loader](//github.com/DKorablin/PEReader/blob/master/PEReader/ImageLoader/Win32Loader.cs)) handle.
Also, there is some loader for testing purposes ([LookupLoader](//github.com/DKorablin/PEReader/blob/master/PEReader/ImageLoader/LookupLoader.cs)). This loader is used for check how much read operations are made while reading the image.

Each loader must be inherit from the interface [IImageLoader](//github.com/DKorablin/PEReader/blob/master/PEReader/ImageLoader/IImageLoader.cs).

    String dll = @"%WINDIR%\System32\Mpegc32f.dll";
    using(PEFile info = new PEFile(StreamLoader.FromFile(dll)))
    {
    }