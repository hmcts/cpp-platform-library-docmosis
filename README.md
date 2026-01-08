# cpp.platform.library.docmosis

This repository is required to provide a version of the com.docmosis jar that is compatible with the cpp platform microservices. It uses the maven shade plugin to build a new docmosis artefact that should be used wherever docmosis is required within a service.

The original com.docmosis jar is a fat jar, that includes an org.json dependency that conflicts with the version previously used on the platform. Unfortunately the docmosis jar does not provide a normal maven based dependency whereby we can exclude the org.json dependency so this library is required.
