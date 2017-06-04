An overview of how Unigram is organized.

### Table of Contents
* [Overview](https://github.com/UnigramDev/Unigram/wiki/Developer-Manual:-Project-structure#overview)
* [Assets](https://github.com/UnigramDev/Unigram/wiki/Developer-Manual:-Project-structure#assets)
* [Libraries](https://github.com/UnigramDev/Unigram/wiki/Developer-Manual:-Project-structure#libraries)
* [Unigram.Api](https://github.com/UnigramDev/Unigram/wiki/Developer-Manual:-Project-structure#unigramapi)
* [Unigram.Core](https://github.com/UnigramDev/Unigram/wiki/Developer-Manual:-Project-structure#unigramcore)
* [Unigram.DesktopService](https://github.com/UnigramDev/Unigram/wiki/Developer-Manual:-Project-structure#unigramdesktopservice)
* [Unigram.Native.Shared](https://github.com/UnigramDev/Unigram/wiki/Developer-Manual:-Project-structure#unigramnativeshared)
* [Unigram.Native.Tasks](https://github.com/UnigramDev/Unigram/wiki/Developer-Manual:-Project-structure#unigramnativetasks)
* [Unigram.Native](https://github.com/UnigramDev/Unigram/wiki/Developer-Manual:-Project-structure#unigramnative)
* [Unigram.Tasks](https://github.com/UnigramDev/Unigram/wiki/Developer-Manual:-Project-structure#unigramtasks)
* [Unigram.Webview](https://github.com/UnigramDev/Unigram/wiki/Developer-Manual:-Project-structure#unigramwebview)
* [Unigram](https://github.com/UnigramDev/Unigram/wiki/Developer-Manual:-Project-structure#unigram)
* [UnigramHost](https://github.com/UnigramDev/Unigram/wiki/Developer-Manual:-Project-structure#unigramhost)
* [Unigram.sln](https://github.com/UnigramDev/Unigram/wiki/Developer-Manual:-Project-structure#unigramsln)

## Overview
An overview of how Unigram is organized.

```
Unigram/
├── Assets/
├── Libraries/
├── Unigram.Api/
├── Unigram.Core/
├── Unigram.DesktopService/
├── Unigram.Native.Shared/
├── Unigram.Native.Tasks/
├── Unigram.Native/
├── Unigram.Tasks/
├── Unigram.Webview/
├── Unigram/
├── UnigramHost/
└── Unigram.sln
```

## Assets
Contains the app and store logos. Both store and app logos are divided in four folders, each one for with a specific background colour.
```
Assets/
├── Square44x44Logo/
│   ├── Debug/
│   ├── Preview/
│   ├── Production/
│   └── Release/
│
└── StoreLogo/
    ├── Debug/
    ├── Preview/
    ├── Production/
    └── Release/
```
This diversification was created so that, in the event of having multiple installations of Unigram on the same device from different sources (e.g. having both Store and debug version), one can easily recognize which one is which.

* **Debug**: purple
* **Preview**: yellow
* **Production**: transparent
* **Release**: gray

## Libraries
Contains the C/C++ libraries on which Unigram relies on.

## Unigram.Api
Project responsible for interfacing with the Telegram backend and exposing related classes to other projects.

## Unigram.Core

## Unigram.DesktopService
Project that allows running a full trusted desktop Win32 service to take advantage of Windows Desktop unique features.

## Unigram.Native.Shared

## Unigram.Native.Tasks

## Unigram.Native

## Unigram.Tasks

## Unigram.Webview


## Unigram
Main project responsible for the pages, logic and app behaviour.

## UnigramHost

## Unigram.sln
Master project VS solution file.