## Hostcode strucuture
### Repository overview
The four folders in this repository are: 
1) **certifcates** - X.509 CA certificates used either to verify an End Device Certificate (stored inside OPTIGA™ Trust M, see Keys and Certificates document or used as an Trust Anchor CA stored by default inside a dedicated Trust Anchor certificate slot inside OPTIGA™ Trust M.
    * **OPTIGA Trust M Infineon Test CA** -  Self-Signed Certificate Authority certificate used to issue test security ship samples
2) **documents** - a folder to store the documentation which comes along with the release
3) **examples**
    * **optiga** - a collection of examples showing usage of various tool box functions of the security chip
    * **tools/protected_update_data_set** - a tool demonstrating how to generate a data set (manifest) for the protected object update
4) **optiga** - core library
5) **pal** - Supported Platform Abstraction Layer implementation. See [Porting guide](#porting_guide)

### <a name="hostcode_architecture"></a>Hostcode architecture

<img src="https://github.com/Infineon/Assets/blob/master/Pictures/optiga_trust_m_software_arch.jpg" width="840">

1. See [Trust M1 Crypt API](https://github.com/Infineon/optiga-trust-m/wiki/Trust-M1-Crypt-API) and [Trust M1 Util API](https://github.com/Infineon/optiga-trust-m/wiki/Trust-M1-Util-API) to know more about optiga_crypt and optiga_util modules
2. Information about the OPTIGA™ Trust M Command Library can be found in the [Solution Reference Manual v1.13](https://github.com/Infineon/optiga-trust-m/blob/master/documents/OPTIGA_Trust_M_V1_Solution_Reference_Manual_v1.13.pdf)
In the same document you can find explanation of all Object IDs (OIDs) available for users as well as detailed technical explanation for all features and envisioned use cases.
3. Infineon I<sup>2</sup>C Protocol implementation details can be found [here](https://github.com/Infineon/optiga-trust-m/blob/master/documents/Infineon_I2C_Protocol_v2.02.pdf)
4. Platform Abstraction Layer (PAL) overview and Porting Guide are presented in the [Wiki](https://github.com/Infineon/optiga-trust-m/wiki/Porting-Guide)

### Supported Host MCUs (PALs)
You might find a list of supported Platforms [here](https://github.com/Infineon/optiga-trust-m/tree/master/pal). These are:
* Infineon XMC microcontrollers

