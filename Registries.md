> > _draft for a future registries doc_
> > _refine + unify language about registries vs package servers_

An underlay registry is a _package server_ with [a web interface, a way of dealing with users]

An underlay registry is a collection of [packages](https://github.com/underlay/overview/blob/master/PACKAGES.md) and interfaces that provide package information.

To resolve package names, the Underlay talks to a registry.  Registries must implement [the underlay registry spec] for reading package information, and can also support interfaces for publishing packages and managing information about packages and users.  

Underlay tools are configured by default to use the public registry at registry.underlay.org.
[link] 

## The default registry
A default registry is maintained at registry.underlay.org, including a common set of public packages.

[summary of r.ul.org interfaces + policies] [summary of packages]   
[summary of the code it runs] [link to repo + design doc]

### Running your own registry
[replicate the code + design of the default registry?] 

## Resolving package names
Every package has a unique URI managed by its parent registry, with a human-readable _package-name_ as the last path element of the URI, with no query or fragment components.  
A URL path to a registry is given as the @base context for JSON-LD data, so that packages can be referenced within that context as "@id": "package-name"

### Package metadata 
Metadata [associated with] packages is used to identify the requested version of a package, and associated dependencies. 

[how to inspect metadata about a [version of a] package]

Common metadata fields include
{name, versions, authors, maintainers, license, URIs, creation and update times}

## Publishing a package to a registry
A package can be published to a registry [describe] from [the command line; your local _[package server](https://github.com/underlay/pkgs)_?].

A package can also be uploaded to a registry through the registry's web site.
This will [pin the package and metadata describing the package] to the registry. 

[tagging a package: descriptions, keywords]

### Updating a package
[managing package information]  
[versioning]  

Changes to a package or its metadata should update its version.

### Deprecating a package
[deprecate]  
[unpublish]

## Accessing packages via a registry
[inspecting metadata]  
[reading a package]  
[installing/adding to your local _package server_]

## Mirroring a registry
[Mirror the pinset of an existing registry: gain a quick local copy]
   
[Does it make sense to think about mirroring a local package server?]
  The root of each package server can be a root that others can add or update from

## Managing user account information
[creating an account; logging in]