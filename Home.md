# ApexAssist Project Setup

> The code analysis in [ApexAssist](https://marketplace.visualstudio.com/items?itemName=KevinJones.apex-assist) is provided by the [apex-link](https://github.com/nawforce/apex-link) library. These instructions are really about how to setup apex-link, any tool based on this library will operate the same way.
 
## MDAPI format projects

The **ApexAssist** extension only activates in workspaces which have a _sfdx-project.json_ file at the root of the workspace. However, in current versions it will happily read both the older MDAPI format metadata and the newer SFDX format metadata files. If you have an older project that can't yet be converted to SFDX format, creating a simple _sfdx-project.json_ file for it will allow to use ApexAssist.

## Project Dependencies

The semantic analysis done by **ApexAssist** requires access to various types of metadata to ensure that the Apex code in classes and triggers is valid. To do this it needs access to:
* Custom Labels
* Custom Objects & Fields, incl. custom settings, platform events, custom metadata and big objects
* Visualforce pages & components
* Flows

Definitions for Standard Objects and platform APIs are built into the tooling.

> For Apex code that only references these types of metadata from its own project then there is no need for additional setup. However, projects that reference metadata that is not provided in the current project will usually require some additional setup steps.   

### Understanding Metadata Layering

The **ApexAssist** analysis organises metadata into a series of layers where each layer adds to the metadata of the layer below. The top-most layer is always for non-namespaced metadata, be that unmanaged metadata or metadata from an unlocked package that does not use a namespace. The bottom most layer contains the platform standard objects and access to platform namespaces such as System or Schema. In the middle you may have namespaced data from managed or unlocked packages. 

For example, a stack of layers may look like:
```
├─Unmanaged
│  └─packageDirectoryA  
├─namespace1
│  ├─packageDirectoryB
│  └─packageDirectoryC
├─namespace2
│  └─packageDirectoryD
└─Platform
```
Here there are four directories that contain metadata, split between 2 namespaces and the "unmanaged" layer. Metadata in _packageDirectoryA_ may reference metadata from package directories B, C & D. However metadata from _packageDirectoryC_ may only reference metadata from package directory D.

This layering is designed to allow **ApexAssist** to support base & extension package analysis as well as having multiple 2GP packages contributing to the same namespace. Note that the model here is subtle different from how an org works in that orgs allow cross layer referencing by default, you are only constrained by deploy ordering. Another way of thinking about this is that the metadata layering is defining a deployment order from bottom to top.

### Layer Construction



