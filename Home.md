## List of Basic Viewpoints

* [Basic Mass viewpoint](https://github.com/eclipse/capella-basic-vp/wiki/Basic-Mass-Viewpoint)
* [Basic Performance viewpoint](https://github.com/eclipse/capella-basic-vp/wiki/Basic-Performance-Viewpoint)
* [Basic Price viewpoint](https://github.com/eclipse/capella-basic-vp/wiki/Basic-Price-Viewpoint)

## Installation

* Apply the procedure of viewpoint installation.
* Activate one or several basic viewpoints (see list of usage restrictions in the Use section below).

## Uninstallation

* Apply the procedure of viewpoint uninstallation. 

## Use

*  Check by right-click on the used diagram that the mode of Synchronization is Unsynchronized else modifications are not displayed in the diagram without diagram refresh.
* Basic Viewpoints behavior is not guaranteed to be correct if multiple viewpoints are activated at the same time on a diagram. Basic viewpoints modifying extended elements (e.g. modifying Parts color depending on the attached Mass/Price status) there might be concurrent modifications leading to incorrect application of styles extensions. **We thus recommend to activate only one viewpoint at a time on a diagram.**
