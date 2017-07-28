# SFUI Wiki  
---  
SFUI is the GUI library used internally by SFEngine for its editing tools (not for in-game UI, for that [TGUI](https://github.com/texus/TGUI) is used).  This repo is for the purpose of developing the GUI itself outside of the engine, to provide a separate project for testing and debugging, and to provide the code independent of the engine so it can be used anywhere.  

The library is open-source, governed by an MIT license (read the license [here](https://github.com/JayhawkZombie/SFUI/blob/master/LICENSE))  

The library is in a state of constant development, and is not guaranteed to always work as expected, as bugs may be introduced and not caught during testing.  As of the time of writing, SFUI comes with the following Widgets pre-made to use:  
 
* Button  
* CheckBox  
* ColorBox (part of a combo widget)  
* ColorPicker (similar to the one provided in PhotoShop)  
* ComboBox  
* GenericContainer (widget class that handles storage and event handling for all child widgets)  
* LineEdit (single-line text input)  
* LineItem (used in ListView)  
* ListView (think ListBox)  
* Menu (used for dropdown menus)  
* MenuBar (menu bar across top of window)  
* Panel (container widget)  
* Popup (modal popup)  
* PopupWindow (a separate OS-window, running in another thread)  
* ProgressBar  
* RainbowStrip (used in the ColorPicker)  
* ScrollBar  
* Selectable (similar to a button, but a click will "select" or "deselect" it)  
* Slider  
* SpinBox  
* Tab  
* TabList  
* TreeRoot (roots in TreeViews that can collapse their content)  
* ValueSlider  
* WidgetTree (ie TreeView)  
* WidgetWindow (highest level widget, it must be used as the most-parent container)  

Read the [[Getting Started|Getting Started]] page for guidance on building the library    
Read the [[Requirements|Requirements]] page for compiler and system requirements  
Read the [[Quick Example|Quick Example]] page for a quick example of using the library  
Read the [[In-Depth|A Deeper Look]] page for an in-depth walk through of the library  
Read the [[WHY?!|WHY?!]] page to see why I made yet _**another**_ GUI library  
Read the [[Planned Updates|Planned Updates]] page to see planned updates and features  
Read the [[Known Issues|Known Issues]] page to see the list of known issues and if/when fixes are planned  

---  

Have an idea? Found a bug? Found something worse? Let me know! Open an issue!  