Selio's versioning might seem a bit odd at first glance. You might see something like `18.12c`, but what does that mean? What's the next version? Why is the version number so high? Cna I safely update?

Let me clarify this for you a bit...

The first digits, in this case `18` are the number of the year without the century mark and signify the number of yearly release of Selio. Every year I will make a final release for the year containing any new non-breaking improvements and start a new yearly release, in this case `19`, where any deprecations are removed and breaking changes are applied. This means that yearly release update should only be applied after considering any breaking changes and removed deprecations against your existing codebase.

The second digits, in this case `12` are the iteration count for the yearly release. Each iteration comes with new non-breaking features, changes, deprecations, bug fixes and improvements and can be safely updated to at any time.

The letter at the end is the hotfix iteration. For example if iteration `12` is introduced with a bug or is incomplete, then a hotfix iteration may be released. Updating in this case is more than safe and is recomended especially if it's for your current release.

A bit odd, I know, but I kind of like it...