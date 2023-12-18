# General

While we did not break legacy behavior of SkyrimVR data handlers, if your DLL requires accessing the list of plugins or formids, you will likely need to update as users start adding ESL mods. 

SkyrimVR ESL support can be added to your SKSEVR dlls in three ways:

1. **RECOMMENDED** [Automatically](#automatically) using ESL-enabled [CommonlibVR](https://github.com/alandtse/commonlibvr) or [CommonLibNG](https://github.com/alandtse/CommonLibVR/tree/ng). Functions have been modified to automatically detect and use.
2. Registering for the VR version of `RE::TESFileCollection*` via [SKSE's Messaging Interface](#skse-messaging-interface)
3. [Using `GetModuleHandle` and `GetProcAddress`](#getprocaddress) to grab the exported function `GetCompiledFileCollectionExtern`. _This is **not recommended** and will require your dll to be GPL-3.0 if used._

# Examples

## Automatically

Build and compile like normal with the latest builds of commonlib. Yes, it's supposed to be that easy.

```cpp
// Get via CommonLibVR or NG handle (recommended)
// Existing functions have been converted.
auto dh = RE::TESDataHandler::GetSingleton();
logger::info("Commonlib TESDataHandler 0x{:x} "sv, reinterpret_cast<uintptr_t>(dh)); // Get Address of TESDataHandler
if (dh)
				logger::info("Commonlib TESDataHandler {} regular {} light"sv, dh->GetLoadedModCount(), dh->GetLoadedLightModCount()); // NG functions with built in support
```

### Porting SSE dlls

To the extent the SSE dll uses the standard CommonLib functions we provide in CommonlibVR/NG, it should `just work` once compiled with CommonLibVR/NG. However, if a dll directly accesses `compiledFileCollection`, then VR must access `VRcompiledFileCollection` instead. **Please also address the case where SkyrimVRESL is not available.** See an example below from [Seasons of Skyrim VR](https://github.com/alandtse/SeasonsOfSkyrim/blob/da990bf9e9ceff9a1773cc29da3a604f6ca6dbb8/src/SeasonManager.cpp#L168-L179).

```cpp
#ifndef SKYRIMVR // SSE version
	const auto&  mods = RE::TESDataHandler::GetSingleton()->compiledFileCollection;
	const size_t actualModCount = mods.files.size() + mods.smallFiles.size();
#else // VR Version
	auto&  mods = RE::TESDataHandler::GetSingleton()->VRcompiledFileCollection; // Note use of the VR version
	size_t actualModCount = 0;
	if (mods) { // SkyrimVRESL is available.
		actualModCount = mods->files.size() + mods->smallFiles.size(); 
	} else { // SkyrimVRESL is not available.
		actualModCount = RE::TESDataHandler::GetSingleton()->loadedModCount;
	}
#endif
```

## SKSE Messaging Interface

1. Copy [src/SkyrimVRESLAPI.h](https://github.com/Nightfallstorm/SkyrimVRESL/tree/main/src/SkyrimVRESLAPI.h) and [src/SkyrimVRESLAPI.cpp](https://github.com/Nightfallstorm/SkyrimVRESL/tree/main/src/SkyrimVRESLAPI.cpp) into your project. For SKSE based modes, use the SKSE variants [src/SkyrimVRESLAPI_SKSE.h](https://github.com/Nightfallstorm/SkyrimVRESL/tree/main/src/SkyrimVRESLAPI_SKSE.h) and [src/SkyrimVRESLAPI_SKSE.cpp](https://github.com/Nightfallstorm/SkyrimVRESL/tree/main/src/SkyrimVRESLAPI_SKSE.cpp) instead.
   - We recommend you use [vcpkg to manage](#manage-dependency-with-vcpkg)
2. Include the header `#include "SkyrimVRESLAPI.h"` (or `SkyrimVRESLAPI_SKSE.h`).
3. Get API doing SKSE PostDataLoaded (any earlier and no data will be available) with `SkyrimVRESLPluginAPI::GetSkyrimVRESLInterface001()`. By default the handle is in the global `g_SkyrimVRESLInterface`.

```cpp
#include "SkyrimVRESLAPI.h"
...
void MessageHandler(SKSE::MessagingInterface::Message* a_message)
{
	if (a_message->type == SKSE::MessagingInterface::kDataLoaded) { // Need to wait till mod data is loaded!
    SkyrimVRESLPluginAPI::GetSkyrimVRESLInterface001()	;  // Request interface
    if (g_SkyrimVRESLInterface) {                        // Use Interface, requires #include "SkyrimVRESLAPI.h"
      const auto version = g_SkyrimVRESLInterface->GetBuildNumber();
      logger::info("Got SkyrimVRESL interface buildnumber {}", version);
      const auto& vrCompiledFiles = g_SkyrimVRESLInterface->GetCompiledFileCollection(); // Grab file collection
      if (vrCompiledFiles) {
        logger::info("Got vrCompiledFiles via SKSE {} regular {} light"sv, vrCompiledFiles->files.size(), vrCompiledFiles->smallFiles.size());
        logger::info("Printing loaded files");
        for (const auto& file : vrCompiledFiles->files) {
          logger::info("Regular file {} recordFlags: {:x} index {:x}",
            std::string(file->fileName),
            file->recordFlags.underlying(),
            file->compileIndex);
        }
        for (const auto& file : vrCompiledFiles->smallFiles) {
          logger::info("Small file {} recordFlags: {:x} index {:x}",
            std::string(file->fileName),
            file->recordFlags.underlying(),
            file->smallFileCompileIndex);
        }
      }
    } else {
            logger::info("SkyrimVRESL not detected");
    }
}
```

### Manage dependency with vcpkg

VCPKG is supported using a custom port found in [cmake/ports/SkyrimVRESL](https://github.com/Nightfallstorm/SkyrimVRESL/tree/main/cmake/ports/SkyrimVRESL).

1. Edit vcpkg.json to add `skyrimvresl`. This is case-sensitive.

```json
{
  ...
  "dependencies": [
    "skyrimvresl",
    ...
  ]
}
```

2. Ensure cmake support [custom ports](https://github.com/microsoft/vcpkg/blob/master/docs/users/config-environment.md#vcpkg_overlay_ports). Example for setting `CmakePresets.json`.

```json
        "VCPKG_OVERLAY_PORTS": {
          "type": "STRING",
          "value": "${sourceDir}/cmake/ports/"
        }
```

3. Copy [cmake/ports/SkyrimVRESL](https://github.com/Nightfallstorm/SkyrimVRESL/tree/main/cmake/ports/SkyrimVRESL) to `/cmake/ports` in your project.
4. Modify CMakeFiles.txt to include the files.

```cmake
#... Populate the SKYRIMVRESL_INCLUDE_DIRS directory
find_path(SKYRIMVRESL_INCLUDE_DIRS "SkyrimVRESLAPI.h")
#... SkyrimVRESLAPI.CPP is necessary to avoid LNK2001 unresolved external symbol errors
add_library(
	${PROJECT_NAME}
	SHARED
	${SKYRIMVRESL_INCLUDE_DIRS}/SkyrimVRESLAPI.cpp
)
#... Needed so SkyrimVRESLAPI.h can be found
target_include_directories(
	${PROJECT_NAME}
	PRIVATE
    #...
		${SKYRIMVRESL_INCLUDE_DIRS}
)
```

## GetProcAddress

This was added for CommonLib and SKSEVR use since they cannot use [SKSE Messaging Interface](#skse-messaging-interface). While this requires no dependency setup, _this is **not recommended** and will require your dll to be GPL-3.0 if used._

```cpp
// Get via GetModuleHandle and GetProcAddress
// This is not intended for regular use and should not be considered stable.
static const RE::TESFileCollection* VRcompiledFileCollection = nullptr;
const auto VRhandle = GetModuleHandle("skyrimvresl");
if (!VRcompiledFileCollection && VRhandle != NULL) {
  const auto GetCompiledFileCollection = reinterpret_cast<const RE::TESFileCollection* (*)()>(GetProcAddress(VRhandle, "GetCompiledFileCollectionExtern"));
  if (GetCompiledFileCollection != nullptr) {
    VRcompiledFileCollection = GetCompiledFileCollection();
  }
  logger::info("Found VRcompiledFileCollection 0x{:x}", reinterpret_cast<std::uintptr_t>(VRcompiledFileCollection));
  if (VRcompiledFileCollection)
    logger::info("VRcompiledFileCollection {} regular {} light"sv, VRcompiledFileCollection->files.size(), VRcompiledFileCollection->smallFiles.size());
}
```
# Changed Functions

This lists the functions changed by SkyrimVRESL. You may need to update if you use any of these:

## CommonLibVR

```cpp
TESDataHandler::GetSingleton()
TESForm* TESDataHandler::LookupForm(FormID a_rawFormID, std::string_view a_modName)
const TESFile* TESDataHandler::LookupLoadedModByName(std::string_view a_modName)
const TESFile* TESDataHandler::LookupLoadedModByIndex(std::uint8_t a_index)
const TESFile* TESDataHandler::LookupLoadedLightModByIndex(std::uint16_t a_index)
```

## CommonLibNG

```cpp
TESDataHandler::GetSingleton()
[[nodiscard]] inline TESFile** GetLoadedMods()
[[nodiscard]] inline const TESFile* const* GetLoadedMods()
[[nodiscard]] inline std::uint8_t GetLoadedModCount()
[[nodiscard]] inline TESFile** GetLoadedLightMods() 
[[nodiscard]] inline const TESFile* const* GetLoadedLightMods()
[[nodiscard]] inline std::uint8_t GetLoadedLightModCount()
FormID TESDataHandler::LookupFormID(FormID a_localFormID, std::string_view a_modName)
FormID TESDataHandler::LookupFormIDRaw(FormID a_rawFormID, std::string_view a_modName)
```

