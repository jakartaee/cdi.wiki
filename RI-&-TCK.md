Red Hat's plans for the CDI RI and TCK
======================================

In general, we plan to have the RI and the TCK track changes as the spec develops. We expect around a 1 month delay between features being designed by the EG and implemented in the RI and tested in the TCK.

TCK
---

Red Hat is planning to hire a full time person to work on the CDI TCK. Initially this person will concentrate on:

* converting all existing tests to arquillian
* increasing coverage around extensions and complex deployment structures, and especially around where these two areas intersect
* increase coverage as needed elsewhere
* aid EG members in writing TCK tests for new features

The TCK will be versioned as 1.1, hosted on GitHub and binaries will be deployed to the JBoss Maven repository (it is planned to synchronise this to central as well, but no ETA yet).

RI
--
Weld will remain as RI, with Ales Justin leading work here. Weld 2.0 will be the first version implementing the CDI 1.1. For more info on non-spec related issues check the [WELD](https://issues.jboss.org/browse/WELD) issue tracker.
