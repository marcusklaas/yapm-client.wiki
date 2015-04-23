This is a brief outline of the new design.

Design goals
------------
- security: no one can read the passwords without the passphrase
- authentication: legitimate users can detect libraries that have been tampered with
- ergonomics: no key files, only a passphrase
- common blocks: use algorithms in the web cryptography API for security and speed wherever possible
- no trusted source required: do not depend on the supplier of the library to be trustworthy, or connections to be secure
- efficiency: keep libraries as tiny as possible
- complexity: keep the scheme as simple as possible

Library verification
-------------------------
The first approach was to use asymmetric cryptography to sign the library. The public key would be stored on the server. When a new version of the library would be uploaded, the server would check its authenticity using the public key. The user would also do this after downloading a library file from the server, so it would not even need to trust the server. This should work. It's just not very ergonomic. Ideally, the user would not have store its private key, but create it every time the library is accessed or updated. This seems to be non-trivial. Many (most?) asymmetric verification schemes can't just create a key pair from a passphrase or string of bytes. Schemes like RSA create their keys using a pseudo random number generator. Those number generators function deterministically once the seed is chosen, however. We could use our passphrase to seed the RNG and run the key generation process afterwards. This should result in identical keys every time we run the key generation algorithm. The problem is that the [Web Cryptography API](http://www.w3.org/TR/WebCryptoAPI) does not provide a way to the set the seed of its internal random number generator. This makes sense, as the random number is free for the implementers to choose. The outcome could differ between different browsers. The only remaining solution is to do the key generation completely in javascript. This is a bad idea for many reasons, so we choose to take a different approach.

Instead, we provide authentication using [HMACs](https://en.wikipedia.org/wiki/Hash-based_message_authentication_code). Every time a library file is transmitted (uploaded or downloaded), we also send a HMAC. The user can take the HMAC of the received library and compare it to the associated hash. This guarantees the authenticity of the library. The transferred object has the following structure:

    {
        hmac: String, // HMAC(passphrase, blob)
        library: String  // json
    }

But this does not prevent any one else from uploading false library files. To achieve this, we store the double hash (`sha1(sha1(password))`) of the password on the server. To authenticate our updates, we send a single hash along with the new library. While eavesdroppers can not use this hash to decrypt the library, they can use it to push updates. For this reason, it is important to communicate with the server over HTTPS. 

The library
===========

The library at its core is an object in JSON. The structure is detailed below:

    {
        api_version: Integer,
        library_version: Integer,
        modified: Integer,  // seconds since epoch
        blob: String // base64 encoded byte stream
    }

The `api_version` property is there to check compatibility between the client and the storage format. 

This `library_version` property protects against accidental write conflicts. The server only accepts updates which increment the `library_version` by one. Image two authenticated users `A` and `B` who are updating the library around the same time. Let's say that they both are at version `1` at the start of our example. Without a versioned system, `A` and `B` would both make their changes, and upload version `2` independently. Since they are both authenticated, the server would accept their changes and serve the last received version, effectively discarding one of the two change sets. Using the scheme above, this cannot happen. Once a library with version `2` has been received, the server will decline the second update. That user should then pull the most recent version, apply its changes to that version and upload the resulting library as version `3`.

The blob is a byte stream encoded in base64. The byte stream reduces to a JSON encoded list of password objects after decryption and inflation. A password object looks like this:

    {
        title: String,
        username: String,
        password: String,
        url: String,
        comment: String
    }

It may be extended with more properties. It is important that additions to the password object coincide with a bump in the API version.

To produce a blob, the list of password objects is encoded as a JSON string. It is then compressed using lz. The resulting byte stream is encrypted using the AES-CBC-256 cypher. The library version is used as initialization vector. The key is derived using a scheme similar to that of WPA2:

    key = PBKDF2(HMAC−SHA1, passphrase, library_version, 4096, 256)
    
where 4096 is the number of iterations and 256 the size of the resulting key in bytes. After encryption, the result is encoded in base64.
