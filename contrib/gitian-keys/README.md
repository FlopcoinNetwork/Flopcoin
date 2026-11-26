PGP keys
========

This folder contains the public keys of developers and active contributors.

The keys are mainly used to sign git commits or the build results of gitian
builds.

You can import the keys into gpg as follows. Also, make sure to fetch the
latest version from the key server to see if any key was revoked in the
meantime.

```sh
gpg --import ./*.pgp
gpg --refresh-keys
```

The official Flopcoin Network release key is `flopcoin-release-key.asc` (fingerprint 7CC271F51753FFA9DCA6FB7775C9E4D974FD659F, details in contrib/gpg/README.md).
