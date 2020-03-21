# Design Philosophy

![](https://raw.githubusercontent.com/HUU/Junction/master/docs/architecture_diagram.png)

Junction is a library first--it provides all of its functionality as callable Python API's.  That library is divided into two distinct API's: the Sync API and the Delta API.  Each represents a different strategy for publishing to Confluence and behave very differently from each other.  The Delta API looks at changes in Git commits and makes only those changes; the Sync API compares the state in Confluence with the state of the filesystem (no git required) and makes updates to bring Confluence back in line.

To enable ease of use, runners are/will be provided for invoking the various API's in different environments.  Right now there is a CLI, but future plans could lead to things like a GitHub action, a VSTS task extension, etc.

The Sync API and Delta API are supported by various libraries which provide common services and utilities, ensuring they are focused exclusively on implementing their stated contracts.  Those libraries are:
* Confluence: a simple (read: shabby) Confluence API client.
* Markdown: convert strings containing markdown into the [Confluence Storage Format](https://confluence.atlassian.com/doc/confluence-storage-format-790796544.html).
* Git: a wrapper for [GitPython[(https://gitpython.readthedocs.io/en/stable/) to simplify interactions with a Git repository.

#### Layering Principle

Libraries, strategies (API's), and runners form 3 distinct layers.  These layers will interact with each other according to the following principles:

* Components within the same layer MUST NOT reference each other.
* Layers can only reference components from lower layer.  Runners can reference strategies and libraries.  Strategies can reference libraries.  Libraries can reference nothing.
* Libraries should be self-contained and follow the interface segregation principle to allow a certain amount of modularity for future needs.

# Delta API

This strategy figures out what needs to happen to Confluence by looking exclusively at Git history.  It looks at each commit in sequence, and based on the changes in that commit, either creates, deletes, updates, or moves the impacted Confluence pages.  **The Delta API assumes the targeted wiki space is entirely managed by Junction.  Manual changes to the wiki done in the Confluence API will not be anticipated or detected by the Delta API, in some cases causing operations to fail.**

This means the Delta API is somewhat fragile.  To combat this, as much of the Delta API as possible is idempotent, so upon hitting a problem the issue can be corrected (either in the wiki by hand, or as a bug fix in Junction) and then re-run without consequences.

The trade-off you get is that VERY LITTLE information needs to be downloaded from Confluence to conduct the synchronization, and the number of changes/API calls made to Confluence is minimal.  This works well for large wikis where downloading the entire page tree could be very expensive.

[See the doc block on top of delta.py for details on the internals.](https://github.com/HUU/Junction/blob/master/src/junction/delta.py)

# Sync API (planned)

This has not been implemented yet, but it is an alternative to the Delta API which has no dependency on Git, it simply reads markdown files out of a given directory tree.

The Sync API will download the entire page tree from Confluence and diff it against the tree on the local filesystem.  All identified differences will then be turned into API calls against Confluence, bringing the wiki in sync with the local filesystem.

The resulting process is very resilient to errors and operator mistakes because it can find and detect any accidental drift in your wiki.  Rerunning sync will always "fix" any mistakes.  The trade-off is it must effectively download your entire wiki to determine what it needs to do.  For large wiki spaces this could take a very long time, require a large number of system resources, and thus simply not be possible.

# Runners

Each runner is standalone and its implementation/design are specific to the nuances of the runners intended environment.

The most generic runner, the CLI, is constructed using the [Click framework](https://click.palletsprojects.com/en/7.x/).  It is designed with automation/CI/CD workflows in mind and many of its arguments can be controlled with environment variables.

# Confluence Package

Python classes/methods for interacting with the Confluence Cloud API.  It implements just enough of the API for Junction to complete its job as the whole API is huge.  All requests are launched with [requests](https://requests.readthedocs.io/en/master/).

There is an internal "API client" which handles request transmission and response decoding.  This is wrapped and exposed as a `Confluence` class which contains nested objects for the different areas of the Confluence API e.g. `Confluence.content` gives access to the Content API.

This public interface isolates the API specifics from the caller, and thus allows for swapping out the implementation transparently.  This is intentional and necessary, as different versions of Confluence feature slightly different API's.  Therefore, if desired, it is possible to implement alternative Confluence libraries that target Confluence Server and other versions/offerings from Atlassian that aren't compatible with the Cloud API.

The internals of the package are largely a set of models (everything, including API requests/responses, is strongly typed in Junction).  There is a hand-rolled (read: janky) module for decoding JSON blobs into these model objects with the help of Python type hints.

# Git Package

This is a wrapper for [GitPython](https://gitpython.readthedocs.io/en/stable/) which helps isolate Git internals from Junction's code, and as much as possible, avoid dependencies on data types not implemented by Junction itself.

The problem is that GitPython is not an abstraction (by design), and so users of it must be keenly aware of Git internals or otherwise they will struggle.  This often leads to making hard-to-catch mistakes which introduce subtle edge cases and failure modes.

This package thus attempts to reduce these burdens by wrapping up the functionality required by Junction.

# Markdown Package

Compiles strings of Markdown (it has no knowledge about files or where the markdown came from) into the [Confluence Storage Format](https://confluence.atlassian.com/doc/confluence-storage-format-790796544.html).

This largely just [Python-Markdown](https://python-markdown.github.io/) with a bunch of add-ons and extensions to make it generate output similar to what the Confluence editor creates.  Since the default output produced by Python-Markdown was already very close to what was needed, the number of changes is minimal.

Overall this project will try to follow GitHub-style markdown since its what most developers are familiar with.  There are some things which simply do not exist in that paradigm however and they are completely custom (e.g. macros).  In these instances, the project will fallback to the conventions encoded in [Znai](https://github.com/testingisdocumenting/znai), a similar project this author is familiar with.

Lastly, it is not the goal of this project to expose ALL the same editing capabilities as Confluence via Markdown.  (1) Some of those things are just no possible/too intricate for markdown; (2) this project is opinionated about what makes a good, readable document.  That means in some instances Junction does not support or only partially supports a given feature.