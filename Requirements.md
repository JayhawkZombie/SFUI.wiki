# Requirements  
---  

The library requires a C++17-compliant compiler.  As of 7/28/2017, VisualStudio 2017 is the only compiler tested for.  

Some C++17 features used are `std::optional`, some `constexpr`, `std::string_view` (when VS15 supports it), and the `filesystem` header (non-exhaustive list).  `std::variant` is being considered, but no use has been found that cannot be done using another method.  The usage of `std::enable_if` will be replaced with `constexpr if` when the non-preview release of VisualStudio 2017 supports it (currently the 15.3 preview supports it, but not the released, non-preview edition).  

As of 7/28/2017, Windows 10, 64-bit is the only OS tested on.  The library is not guaranteed to work on any other OS at this time.  There are not any current plans to expand the GUI to other platforms until SFEngine does so.  The library will not be written to support any OS older than Windows 8.1 when the OS support is expanded.  

---  

If you choose to not use the VS solution file provided to build the library, you must use the following configuration when building:  

* Command-line -D_SCL_SECURE_NO_WARNINGS (to hide a BOOST warning)  
* Preprocessor definitions: _DEBUG;_CONSOLE;SFML_STATIC;SFUI_INCLUDE_EXPERIMENTAL;  
* Basic Runtime Checks: Default  
* Runtime Library: Multi-threaded Debug (/MTd)  
* C++ Language Standard: ISO C++ Latest Draft Standard (/std:c++latest)  
* Precompiled Header: Not Using Precompiled Headers  
* For the Linker's output directory, it is recommended you use `$(OutputPath)$(TargetName)$(TargetExt)`  

SFML must be linked statically, as must [SelbaWard](https://github.com/Hapaxia/SelbaWard) and [Kairos](https://github.com/Hapaxia/Kairos)  

