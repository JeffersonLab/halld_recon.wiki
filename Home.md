Welcome to the halld_recon wiki!
# Basics
halld_recon is a software package based on JANA and written in C++. It contains a collection of libraries that allow the reconstruction of charged particle tracks and neutral particle showers based on real data provided by the HallD DAQ system in EVIO format or from Monte Carlo simulations in hddm format. The two main executables are hd_anal and hd_root.

## The plugin concept
There are two basic types of plugins, _**Factory plugins**_ and _**regular plugins**_. While Factory plugins are compiled and organized in libraries and linked directly into the executables and as such directly accessible by the user the use of regular plugins need to be explicitly requested by the user on the command line.

### Factory Plugins
Examples of Factory plugins can be found in src/libraries/ where the plugins are separated by their main task like handling the data from the forward calorimeter FCAL. A skeleton of a Factory plugin is created with the perl script  _mkfactory_plugin_. It will create a header file ".h" and a ".cc" program file. In addition the hooks for this Factory plugin need to be added to the factory initialization file AAAA_init.cc where AAAA represents the library name.

### Regular Plugins
Examples of regular plugins can be found for example in src/plugins/. A regular plugin can be created and used anywhere in you file system and does not need to be located inside the halld_recon hierarchy files structure. The skeleton of a regular plugin is created with the perl script _mkplugin_. It will also create a header file ".h" and a ".cc" program file as well as the necessary SConstruct file to be used with scons to compile and link the code. Such a plugin is "stand alone" meaning in order to be used it has to be specified on the command line by the user when executing programs like hd_root or hd_anal with the command line parameter -PPLUGINS=ZZZZZ where ZZZZZ is the name of the plugin.
 
