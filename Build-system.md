# Build system

For simplifying testing, profiling, debugging and realising project on different platforms, I decided to use **premake5** tool for generation build files.

## Generate project build files

Please run next command for generation Makefile
```bash
➜  ft_irc git:(6-create-build-system) ✗ premake5 gmake
Building configurations...
Running action 'gmake'...
Generated Makefile...
Generated ircserv.make...
Done (40ms).
```

Now we have Makefile for compilation project on UNIX OSes.
```bash
➜  ft_irc git:(6-create-build-system) ✗ make    
==== Building ircserv (release) ====
Creating tmp/Release-macosx
main.cpp
Creating bin/Release-macosx
Linking ircserv
➜  ft_irc git:(6-create-build-system) ✗ make config=release
==== Building ircserv (release) ====
➜  ft_irc git:(6-create-build-system) ✗ make config=debug  
==== Building ircserv (debug) ====
Creating tmp/Debug-macosx
main.cpp
Creating bin/Debug-macosx
Linking ircserv
➜  ft_irc git:(6-create-build-system) ✗ make config=profile
==== Building ircserv (profile) ====
Creating tmp/Profile-macosx
main.cpp
Creating bin/Profile-macosx
Linking ircserv
➜  ft_irc git:(6-create-build-system) ✗ make config=final 
==== Building ircserv (final) ====
Creating tmp/Final-macosx
main.cpp
Creating bin/Final-macosx
Linking ircserv
```

For getting help message run
```bash
➜  ft_irc git:(6-create-build-system) ✗ make help
Usage: make [config=name] [target]

CONFIGURATIONS:
  release
  debug
  profile
  final

TARGETS:
   all (default)
   clean
   ircserv

For more information, see https://github.com/premake/premake-core/wiki
```

For premake5 learning you can open link in _Resourses_ section. For short overview of all actions, please, use next command
```bash
➜  ft_irc git:(6-create-build-system) ✗ premake5 --help
Premake 5.0.0-beta1, a build script generator
Copyright (C) 2002-2021 Jason Perkins and the Premake Project
Lua 5.3 Lua 5.3.5  Copyright (C) 1994-2018 Lua.org, PUC-Rio

Usage: premake5 [options] action [arguments]

OPTIONS - General

 --debugger          Start MobDebug remote debugger. Works with ZeroBrane Studio
 --fatal             Treat warnings from project scripts as errors
 --file=FILE         Read FILE as a Premake script; default is 'premake5.lua'
 --help              Display this information
 --insecure          forfit SSH certification checks.
 --interactive       Interactive command prompt
 --os=VALUE          Generate files for a different operating system; one of:
     aix              IBM AIX
     android          Android
     bsd              OpenBSD, NetBSD, or FreeBSD
     haiku            Haiku
     hurd             GNU/Hurd
     ios              iOS
     linux            Linux
     macosx           Apple Mac OS X
     solaris          Solaris
     windows          Microsoft Windows

 --scripts=PATH      Search for additional scripts on the given path
 --systemscript=FILE Override default system script (premake5-system.lua)
 --verbose           Generate extra debug text output
 --version           Display version information

OPTIONS - compilers

 --cc=VALUE     Choose a C/C++ compiler set; one of:
     clang       Clang (clang)
     gcc         GNU GCC (gcc/g++)
     mingw       MinGW GCC (gcc/g++)

 --dc=VALUE     Choose a D compiler; one of:
     dmd         Digital Mars (dmd)
     gdc         GNU GDC (gdc)
     ldc         LLVM LDC (ldc2)

 --dotnet=VALUE Choose a .NET compiler set; one of:
     mono        Novell Mono (mcs)
     msnet       Microsoft .NET (csc)
     pnet        Portable.NET (cscc)


ACTIONS

 clean             Remove all binaries and generated files
 codelite          Generate CodeLite project files
 gmake             Generate GNU makefiles for POSIX, MinGW, and Cygwin
 gmake2            Generate GNU makefiles for POSIX, MinGW, and Cygwin
 vs2005            Generate Visual Studio 2005 project files
 vs2008            Generate Visual Studio 2008 project files
 vs2010            Generate Visual Studio 2010 project files
 vs2012            Generate Visual Studio 2012 project files
 vs2013            Generate Visual Studio 2013 project files
 vs2015            Generate Visual Studio 2015 project files
 vs2017            Generate Visual Studio 2017 project files
 vs2019            Generate Visual Studio 2019 project files
 vs2022            Generate Visual Studio 2022 project files
 xcode4            Generate Apple Xcode 4 project files

For additional information, see https://premake.github.io
```

***
# Resourses

1. [Premake docs](https://premake.github.io/docs/)