<a name="crypt_api"></a>

[tocstart]: # (toc start)

  * optiga_crypt.h
    * [optiga_crypt_create](#optiga_crypt_create)
    * [optiga_crypt_random](#optiga_crypt_random)
    * [optiga_crypt_hash_start](#optiga_crypt_hash_start)
    * [optiga_crypt_hash_update](#optiga_crypt_hash_update)
    * [optiga_crypt_hash_finalize](#optiga_crypt_hash_finalize)
    * [optiga_crypt_ecc_generate_keypair](#optiga_crypt_ecc_generate_keypair)
    * [optiga_crypt_ecdsa_sign](#optiga_crypt_ecdsa_sign)
    * [optiga_crypt_ecdsa_verify](#optiga_crypt_ecdsa_verify)
    * [optiga_crypt_ecdh](#optiga_crypt_ecdh)
    * [optiga_crypt_rsa_generate_keypair](#optiga_crypt_rsa_generate_keypair)
    * [optiga_crypt_rsa_sign](#optiga_crypt_rsa_sign)
    * [optiga_crypt_rsa_verify](#optiga_crypt_rsa_verify)
    * [optiga_crypt_rsa_encrypt_message](#optiga_crypt_rsa_encrypt_message)
    * [optiga_crypt_rsa_encrypt_session](#optiga_crypt_rsa_encrypt_session)
    * [optiga_crypt_rsa_decrypt_and_export](#optiga_crypt_rsa_decrypt_and_export)
    * [optiga_crypt_rsa_decrypt_and_store](#optiga_crypt_rsa_decrypt_and_store)
    * [optiga_crypt_rsa_generate_pre_master_secret](#optiga_crypt_rsa_generate_pre_master_secret)
    * [optiga_crypt_tls_prf_sha256](#optiga_crypt_tls_prf_sha256)
    * [OPTIGA_CRYPT_SET_COMMS_PROTOCOL_VERSION](#OPTIGA_CRYPT_SET_COMMS_PROTOCOL_VERSION)
    * [OPTIGA_CRYPT_SET_COMMS_PROTECTION_LEVEL](#OPTIGA_CRYPT_SET_COMMS_PROTECTION_LEVEL)
    * [optiga_crypt_destroy](#optiga_crypt_destroy)

[tocend]: # (toc end)

# <a name="optiga_crypt_create"></a>optiga_crypt_create

  * **Prototype**
	```c
    optiga_crypt_t* optiga_crypt_create(uint8_t optiga_instance_id,
                                        callback_handler_t handler,
                                        void * caller_context);
	```
  * **Description:**  Create an instance of `optiga_crypt_t`.
	* Stores the callers context and callback handler.
	* Allocate memory for `optiga_crypt_t`.
  * **Pre Conditions:**  None
  * **Arguments:**
	* `optiga_instance_id`:  Indicates the OPTIGA instance to be associated with `optiga_crypt_t`. Value should be defined as below
	  * `OPTIGA_INSTANCE_ID_0`: Indicate created instance will be part of OPTIGA with slave address 0x30.
	* `handler`: Valid pointer to callback function
	* `caller_context`: Pointer to upper layer context, contains user context data
  * **Returns:** 
	* `optiga_crypt_t` On success function will return pointer of `optiga_crypt_t`
	* `NULL` Either of one:
	  * Input arguments are NULL.
	  * OPTIGA_CMD_MAX_REGISTRATIONS number of instances are already created.
	  * Low layer function fails.
  * **Example:**
  ```c
        void example_optiga_crypt_create(void)
        {
             optiga_crypt_t * me = NULL;
             
             me = optiga_crypt_create(0, optiga_crypt_callback, NULL);

             if (NULL == me)
             {
                 printf("optiga_crypt_create() failed.");
                 break;
             }
        }
  ```

# <a name="optiga_crypt_random"></a>optiga_crypt_random

  * **Prototype**
	```c
	optiga_lib_status_t optiga_crypt_random(optiga_crypt_t * me,
                                            optiga_rng_type_t rng_type,
                                            uint8_t * random_data,
                                            uint16_t random_data_length);
	```
  * **Description:**  Generates the requested random stream of data for the user provided length. Invokes `optiga_cmd_get_random` API, based on the input arguments to retrieve random data. 
  * **Pre Conditions:**  The application on OPTIGA must be opened using `optiga_util_open_application` before using this API.
  * **Arguments:**
    * `me`: Valid instance of `optiga_crypt_t` created using [optiga_crypt_create](#optiga_crypt_create).
	* `rng_type`:  Type of random number generator
	  * The input must be from `optiga_rng_type`.
	    * `OPTIGA_RNG_TYPE_TRNG`: Using true random number generator
	    * `OPTIGA_RNG_TYPE_DRNG`: Using true deterministic number generator
	  * Argument check for rng_type is not done since OPTIGA will provide an error for invalid rng_type.
	* `random_data`: Pointer to the buffer into which random data is stored, must not be NULL.
	* `random_data_length`: Length of random data to be generated.
	    *  Range should be 8 - 256 bytes.
	    *  Length validation is not done, since OPTIGA will provide an error for invalid random_data_length.
  * **Returns:** 
    * `OPTIGA_CRYPT_SUCCESS` Successful invocation.
	* `OPTIGA_CRYPT_ERROR_INVALID_INPUT`  Wrong Input arguments provided.
	* `OPTIGA_CRYPT_ERROR_INSTANCE_IN_USE` The previous operation with the same instance is not complete.
	* `OPTIGA_DEVICE_ERROR` Command execution failure in OPTIGA and the LSB indicates the error code.
	    * Refer to the [Solution Reference Manual](documents/OPTIGA_Trust_M1_Solution_Reference_Manual_v1.00.pdf)
  * **Example:**  See [example_optiga_crypt_random.c](examples/optiga/example_optiga_crypt_random.c)
  * **Note:**
    * For **protected I2C communication**, Refer to [OPTIGA_CRYPT_SET_COMMS_PROTECTION_LEVEL](#OPTIGA_CRYPT_SET_COMMS_PROTECTION_LEVEL)
    * Error codes from lower layers will be returned as it is.
    * The maximum value of the `random_data_length` parameter is size of buffer `random_data`. In case the value is greater than buffer size, memory corruption can occur.
  
# <a name="optiga_crypt_hash_start"></a>optiga_crypt_hash_start

* **Prototype**
```c
    optiga_lib_status_t optiga_crypt_hash_start(optiga_crypt_t * me,
                                            optiga_hash_context_t * hash_ctx);
```
* **Description:**   Updates hashing for the given data and hash context then export the updated hash context. Update the input hash context. Exports the hash context to caller.
* **Pre Conditions:**  The application on OPTIGA must be opened using [`optiga_util_open_application`](#optiga_util_open_application) before using this API. `optiga_hash_context_t` from [`optiga_crypt_hash_start`](#optiga_crypt_hash_start) or [`optiga_crypt_hash_update`](#optiga_crypt_hash_update) must be available.
* **Arguments:**
    * `me`: Valid instance of `optiga_crypt_t` created using #optiga_crypt_create.
	* `hash_ctx`: Pointer to `optiga_hash_context_t` to store the hash context from OPTIGA. The input **hash_algo** in  **hash_ctx** must be from `optiga_hash_type`.
* **Returns:** 
	* `OPTIGA_CRYPT_SUCCESS` Successful invocation.
	* `OPTIGA_CRYPT_ERROR_INVALID_INPUT` Wrong Input arguments provided.
	* `OPTIGA_CRYPT_ERROR_INSTANCE_IN_USE` The previous operation with the same instance is not complete.
	* `OPTIGA_DEVICE_ERROR` Command execution failure in OPTIGA and the LSB indicates the error code. Refer to the the [Solution Reference Manual](documents/OPTIGA_Trust_M1_Solution_Reference_Manual_v1.00.pdf)
* **Example:**  Refer to the [example_optiga_crypt_hash.c](examples/optiga/example_optiga_crypt_hash.c)
* **Notes:**
    * For **protected I2C communication**, Refer to [OPTIGA_CRYPT_SET_COMMS_PROTECTION_LEVEL](#OPTIGA_CRYPT_SET_COMMS_PROTECTION_LEVEL)
    * Error codes from lower layers will be returned as it is.
    * User must save the output hash context for further usage as OPTIGA does not store it internally.

# <a name="optiga_crypt_hash_update"></a>optiga_crypt_hash_update

* **Prototype**
```c
    optiga_lib_status_t optiga_crypt_hash_update(optiga_crypt_t * me,
                                                 optiga_hash_context_t * hash_ctx,
                                                 uint8_t source_of_data_to_hash,
                                                 const void * data_to_hash);
```
* **Description:**    Updates hashing for the given data and hash context then export the updated hash context. Update the input hash context. Exports the hash context to caller.
* **Pre Conditions:**  The application on OPTIGA must be opened using [`optiga_util_open_application`](#optiga_util_open_application) before using this API. `optiga_hash_context_t` from [`optiga_crypt_hash_start`](#optiga_crypt_hash_start) or [`optiga_crypt_hash_update`](#optiga_crypt_hash_update) must be available. 
* **Arguments:**
    * `me`: Valid instance of #optiga_crypt_t created using #optiga_crypt_create. 
	* `hash_ctx`:  Pointer to #optiga_hash_context_t that contains hash context and algorithm information.
	* `source_of_data_to_hash`: Data from host / Data in optiga. Must be one of the below
        * `OPTIGA_CRYPT_HOST_DATA` or Non-Zero value ,if source of data is from Host.
        * `OPTIGA_CRYPT_OID_DATA`, if the source of data is from OPITGA.
    * `data_to_hash`: Data for hashing either in `hash_data_from_host` or in `hash_data_in_optiga`
* **Returns:** 
	* `OPTIGA_CRYPT_SUCCESS` Successful invocation.
	* `OPTIGA_CRYPT_ERROR_INVALID_INPUT` Wrong Input arguments provided.
	* `OPTIGA_CRYPT_ERROR_INSTANCE_IN_USE` The previous operation with the same instance is not complete.
	* `OPTIGA_DEVICE_ERROR` Command execution failure in OPTIGA and the LSB indicates the error code. Refer to the the [Solution Reference Manual](documents/OPTIGA_Trust_M1_Solution_Reference_Manual_v1.00.pdf)
* **Example:**  Refer to the [example_optiga_crypt_hash.c](examples/optiga/example_optiga_crypt_hash.c)
* **Note:**
    * For **protected I2C communication**, Refer to [OPTIGA_CRYPT_SET_COMMS_PROTECTION_LEVEL](#OPTIGA_CRYPT_SET_COMMS_PROTECTION_LEVEL)
    * Error codes from lower layers will be returned as it is.
    * User must save the output hash context for further usage as OPTIGA does not store it internally.

# <a name="optiga_crypt_hash_finalize"></a>optiga_crypt_hash_finalize

* **Prototype**
```c
    optiga_lib_status_t optiga_crypt_hash_finalize(optiga_crypt_t * me,
                                                   optiga_hash_context_t * hash_ctx,
                                                   uint8_t * hash_output);
```
* **Description:**  Finalizes the hash context and returns hash as output. Finalize the hash from the input hash context. Exports the finalized hash.
  * **Pre Conditions:**  The application on OPTIGA must be opened using [`optiga_util_open_application`](#optiga_util_open_application) before using this API. `optiga_hash_context_t` from [`optiga_crypt_hash_start`](#optiga_crypt_hash_start) or [`optiga_crypt_hash_update`](#optiga_crypt_hash_update) must be available. 
* **Arguments:**
    * `me`: Valid instance of `optiga_crypt_t` created using #optiga_crypt_create.
	* `hash_ctx`:  Pointer to `optiga_hash_context_t` containing hash context from OPTIGA, must not be NULL.
	* `hash_output`:   Pointer to the buffer which holds the finalized hash.
* **Returns:** 
	* `OPTIGA_CRYPT_SUCCESS` Successful invocation.
	* `OPTIGA_CRYPT_ERROR_INVALID_INPUT` Wrong Input arguments provided.
	* `OPTIGA_CRYPT_ERROR_INSTANCE_IN_USE` The previous operation with the same instance is not complete.
	* `OPTIGA_DEVICE_ERROR` Command execution failure in OPTIGA and the LSB indicates the error code. Refer to the the [Solution Reference Manual](documents/OPTIGA_Trust_M1_Solution_Reference_Manual_v1.00.pdf)
* **Example:**  Refer to the [example_optiga_crypt_hash.c](examples/optiga/example_optiga_crypt_hash.c)
* **Note:**
    * For **protected I2C communication**, Refer to [OPTIGA_CRYPT_SET_COMMS_PROTECTION_LEVEL](#OPTIGA_CRYPT_SET_COMMS_PROTECTION_LEVEL)
    * Error codes from lower layers will be returned as it is.
    * Hash context is not updated by this API. This can be used later to fulfill intermediate hash use-cases.
    * User must save the output hash context for further usage as OPTIGA does not store it internally.

# <a name="optiga_crypt_ecc_generate_keypair"></a>optiga_crypt_ecc_generate_keypair

* **Prototype**
```c
    optiga_lib_status_t optiga_crypt_ecc_generate_keypair(optiga_crypt_t * me,
                                                          optiga_ecc_curve_t curve_id,
                                                          uint8_t key_usage,
                                                          bool_t export_private_key,
                                                          void * private_key,
                                                          uint8_t * public_key,
                                                          uint16_t * public_key_length);
```
* **Description:**     Generates an ECC key-pair based on the type of the key. Generate an ECC key pair using OPTIGA. If export is requested, Exports the private key else stores it in the input private key OID. Always exports the public key.
* **Pre Conditions:**  The application on OPTIGA must be opened using [`optiga_util_open_application`](#optiga_util_open_application) before using this API.
* **Arguments:**
    * `me`: Valid instance of #optiga_crypt_t created using #optiga_crypt_create. 
	* `curve_id`:              ECC curve id.
		* `OPTIGA_ECC_CURVE_NIST_P_256`
		* `OPTIGA_ECC_CURVE_NIST_P_384`
	* `key_usage`:             Key usage defined by `optiga_key_usage_t`. Values from #optiga_key_usage can be logically ORed and passed. It is ignored if export_private_key is TRUE (1).
		* `OPTIGA_KEY_USAGE_AUTHENTICATION`:
		* `OPTIGA_KEY_USAGE_SIGN`
		* `OPTIGA_KEY_USAGE_KEY_AGREEMENT`
		* `OPTIGA_KEY_USAGE_ENCRYPTION`
	* `export_private_key`:   
		* `TRUE (1)` Exports both private key and public key to the host
		* `FALSE (0)` Exports only public key to the host. The input key_usage is ignored.
	* `private_key`:           Buffer to store private key or private key OID of OPTIGA, must not be NULL.  If export_private_key is TRUE, assign pointer to a buffer to store private key. The size of the buffer must be sufficient enough to accommodate the key type and additional DER encoding formats. Private Key can either be a non-volatile Device Private Key OR a Session Context for volatile Device Private Key, in which case the generated Key has to be stored in the respective Session Context and can later be addressed, i.e. Private Key OIDs: 0xE0F0 (usually ocupied by a preinstalled private key), 0xE0F1, 0xE0F2, 0xE0F3; Session Context OIDs: 0xE100, 0xE101, 0xE102, 0xE103  
	* `public_key`:            Buffer to store public key, must not be NULL.
	* `public_key_length`:     Pointer ot the public key length, initially set as size of `public_key` buffer, later updated as actual length of `public_key`.
* **Returns:** 
	* `OPTIGA_CRYPT_SUCCESS` Successful invocation.
	* `OPTIGA_CRYPT_ERROR_INVALID_INPUT` Wrong Input arguments provided.
	* `OPTIGA_CRYPT_ERROR_INSTANCE_IN_USE` The previous operation with the same instance is not complete.
	* `OPTIGA_DEVICE_ERROR` Command execution failure in OPTIGA and the LSB indicates the error code. Refer to the the [Solution Reference Manual](documents/OPTIGA_Trust_M1_Solution_Reference_Manual_v1.00.pdf)
* **Example:**  Refer to the [example_optiga_crypt_ecc_generate_keypair.c](examples/optiga/example_optiga_crypt_ecc_generate_keypair.c)
* **Note:**
    * For **protected I2C communication**, Refer to [OPTIGA_CRYPT_SET_COMMS_PROTECTION_LEVEL](#OPTIGA_CRYPT_SET_COMMS_PROTECTION_LEVEL)
    * Error codes from lower layers will be returned as it is.
