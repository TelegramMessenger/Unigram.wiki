A list of frequently asked question on the development process of Unigram.

### Why do I have to use Visual Studio 2017 version 15.3? Can't I use VS2015?
Some dependencies like Net.Core 5.4+ and Net.Native 1.7+ [explicitly require](https://www.nuget.org/packages/Microsoft.NETCore.UniversalWindowsPlatform/) Visual Studio 2017 version 15.3.

⚠️ If you're brave enough you can try to find a workaround and force these dependencies on VS2015 but keep in mind that this could potentially break your current environment so we **strongly advice against it**.