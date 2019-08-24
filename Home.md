# Introduction
Exotic Matter (XM) is modeling library for Minecraft modding with powerful features:

A partial list of current capabilities: 
* Dynamic mesh specification, generation and baking
* Low-allocation design with high-performance caching, suitable for run-time operation
* Texture library and registry
* Automatic mesh painting based on texture and surface metadata
* Connected textures and shapes
* Multi-layer texture effects (currently up to three textures per surface)
* Multi-block textures
* Built-in mesh primitives
* Constructive Solid Geometry operarations on meshes
* Support for custom textures, primitives

## Things to Know
* XM is *big*.  As more textures are added, it will only get bigger.  Do not nest it.  If you are looking for a lightweight, minimal-dependency library, this isn't it.
* XM is currently in early alpha. Expect significant bugs and breaking changes to be the norm for some time.
* Code quality is variable.  Work on XM started in Minecraft 1.7.10 days, while I was still learning Java. Originally it was never meant to be offered as a library for other mods. It has been ported and refactored multiple times.  Constructive suggestions or even pull requests regarding specific functionality are welcome - stylistic complaints are likely to be ignored. 

# Getting started
There is no external documentation (this wiki is a lie!) and the javadocs, when they exist at all, may be actively misleading due to the many changes this codebase has seen.

Until those problems are corrected, the best way to learn the basics is by cloning or forking [Exotic-Blocks](https://github.com/grondag/exotic-blocks) and studying the examples in the `test` package.  Those classes contain the code I used to test currently-working features and the project itself demonstrated how to set up the dev environment.

You can also leave questions (or look for answers) on [my discord](https://discord.gg/7NaqR2e)