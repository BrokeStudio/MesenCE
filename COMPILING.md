## Windows

Install the vcpkg component in Visual Studio or set `VCPKG_ROOT` to a standalone vcpkg installation.
MSBuild restores static libcurl with Schannel from `vcpkg.json` on the first build.

1) Open the solution in Visual Studio (2022 or 2026)
2) Compile as `Release`/`x64`
3) Set the startup project to the `UI` project and run

## Linux

To build under Linux you need a version of Clang or GCC that supports C++17.  

Additionally, install SDL2, the libcurl development package (`libcurl4-openssl-dev` on Ubuntu) and the [.NET 10 SDK](https://learn.microsoft.com/en-us/dotnet/core/install/linux).

Once SDL2 and the .NET 10 SDK are installed, run `make` to compile with Clang.  
To compile with GCC instead, use `USE_GCC=true make`.  
**Note:** Mesen usually runs faster when built with Clang instead of GCC.


## macOS

The macOS SDK provides libcurl.

To build macOS, install SDL2 (i.e via Homebrew) and the [.NET 10 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/10.0).  

Once SDL2 and the .NET 10 SDK are installed, run `make`.