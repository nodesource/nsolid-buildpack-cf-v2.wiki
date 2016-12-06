While the buildpack is running, it will access the following websites, to download resources:

* <https://github.com/nodesource/nsolid-buildpack-cf.git> - the buildpack itself, if using via url
* <https://nodejs.org/dist/> - to access the Node.js release tarballs (eventually will not need this)
* <https://s3-us-west-2.amazonaws.com/nodesource-public-downloads> - to access N|Solid release tarballs
* websites accessed via `npm install`