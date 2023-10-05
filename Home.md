# Welcome to sus-db Wiki
sus-db is a Python module that facilitates secure storage and retrieval of hashed user strings. This wiki serves as a comprehensive guide to understanding, implementing, and utilizing sus-db effectively.

## What is sus-db?
sus-db is a versatile Python module designed to securely store user strings by hashing and encrypting them. It provides methods to generate secured user strings and verify user credentials against stored hashes. It builds on top of the python native dbm module and adds more functionality as described in the features below. It also encapsulates the dbm database with a redis db that sits on top of it.

## Key Features
* Secure Storage: Hash and store user strings securely.
* Secured User Strings: Generate unique and secure user strings.
* Verification: Verify user credentials against stored hashes.
* Flexible Integration: Can be integrated with Redis for enhanced functionality.
