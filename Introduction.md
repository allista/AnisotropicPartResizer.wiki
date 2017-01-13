**AnisotropicPartResizer** is a plugin for Kerbal Space Program intended for modders.

It is a part of [AT_Utils](https://github.com/allista/AT_Utils) library and won't work without it.

APR allows you to resize parts in Editor using two parameters: the *size* that scales all 3 dimensions equally, and the *aspect* that changes only Y (length) dimension. It also provides a mechanism to link resize limits to TechTree nodes, so that resizing may be integrated into career game as a purchasable feature.

Parameters of a resized part and its modules are modified using a set of provided updaters. If you want to resize a part with custom-made modules, you need to link your sources against APR library and write your own updater (which is extremely simple). Resizing of custom modules using PartMessages **will be supported** in the future.