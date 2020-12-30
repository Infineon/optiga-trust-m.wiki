# Introduction
This page is intended for user who want to understand the inner workings of the shielded connection (encrypted I2C communication)
To get a basic introduction please read this [page](https://github.com/Infineon/optiga-trust-m/wiki/Shielded-Connection-101).
The official documentation of the shielded connection can be found [here](https://github.com/Infineon/optiga-trust-m/blob/master/documents/Infineon_I2C_Protocol_v2.02.pdf). 

# In a Nutshell
The Shielded Connection is a mechanism to protect the confidentiality and authenticity of I2C data between OPTIGA(TM) Trust M and MCU.
A shared symmetric secret (pairing secret) is used on both side to derive session keys. The proprietary protocol is inspired by the TLS handshake protocol based on preshared secrets. Once the shielded connection is established the user can choose following operation mode:

* Full encryption (encrypt commands and responses)
* Command only
* Response only

# How it works
Establishing the Shielded Connection can be devided into 4 steps.

* Generate random number on OPTIGA(TM) Trust M (slave)
* Derive session key
* MCU (master) authentication
* OPTIGA(TM) Trust M (slave) authentication

After this steps the encryption and authentication of commands/responses between the MCU and OPTIGA(TM) Trust M is enabled.

# Random number and session key derivation
# MCU (master authentication)
# OPTIGA(TM) Trust M (slave) authentication



