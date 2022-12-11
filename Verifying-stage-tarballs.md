The [downloads page](https://www.gentoo.org/downloads/#other-arches) for Gentoo is super busy, and my eyes just kind of scan over it, missing where to find the signatures.

At the bottom of each block, there's a section that says "Details (contents, hashes and signatures)". Click the link that says "Stage 3", and that will take you to the current set of signatures. You might have to navigate to find the right signatures for the profile you downloaded.

Then you need the keys to verify the signatures:

(From https://www.gentoo.org/downloads/signatures/ )

```
wget -O - https://qa-reports.gentoo.org/output/service-keys.gpg | gpg --import
gpg --verify <foo.asc>
```