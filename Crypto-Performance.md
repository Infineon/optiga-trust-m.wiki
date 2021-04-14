
I<sup>2</sup>C Fast Mode (400KHz)
* Without power limitation
* @ 25°C
* VCC = 3.3V
* RSA Signature scheme: RSA SSA PKCS#1 v1.5 without hashing
* ECDSA Signature scheme: ECDSA FIPS 186-3 without hashing
* Encryption/Decryption scheme: RSAES PKCS#1 v1.5
* Hash scheme: SHA256
* Key Derivation scheme: TLS v1.2 PRF SHA256
* RSA Key size: 2048 bits
* ECC Key size: 256 bits (NIST P-256)

## OPTIGA Trust M1

<table class="tg">
  <tr>
    <th class="tg-fymr">Scheme</th>
    <th class="tg-fymr">Algorithm</th>
    <th class="tg-fymr">Performance in ms<sup>1</sup></th>
    <th class="tg-fymr">Performance with Shielded Connection in ms<sup>1</sup></th>
    <th class="tg-fymr">Notes</th>
  </tr>
  <tr>
    <td class="tg-c3ow" rowspan="2">Calcualte Signature</td>
    <td class="tg-0pky">RSA</td>
    <td class="tg-0pky">~310</td>
    <td class="tg-0pky">~315</td>
    <td class="tg-0pky" rowspan="4">Doesn't include message hashing before calling a toolbox funciton</td>
  </tr>
  <tr>
    <td class="tg-0pky">ECDSA</td>
    <td class="tg-0pky">~60</td>
    <td class="tg-0pky">~65</td>
  </tr>
  <tr>
    <td class="tg-c3ow" rowspan="2">Verify signature</td>
    <td class="tg-0pky">RSA</td>
    <td class="tg-0pky">~45</td>
    <td class="tg-0pky">~55</td>
  </tr>
  <tr>
    <td class="tg-0pky">ECDSA</td>
    <td class="tg-0pky">~85</td>
    <td class="tg-0pky">~90</td>
  </tr>
  <tr>
    <td class="tg-0pky">Diffie-Hellman key agreement</td>
    <td class="tg-0pky">ECC</td>
    <td class="tg-0pky">~60</td>
    <td class="tg-0pky">~65</td>
    <td class="tg-0pky">Based on ephemeral key pair</td>
  </tr>
  <tr>
    <td class="tg-c3ow" rowspan="2">Key pair generation </td>
    <td class="tg-0pky">RSA</td>
    <td class="tg-0pky">~2900<sup>2</sup></td>
    <td class="tg-0pky">~2910</td>
    <td class="tg-0pky">Generate 2048 bit RSA key pair</td>
  </tr>
  <tr>
    <td class="tg-0pky">ECC</td>
    <td class="tg-0pky">~75</td>
    <td class="tg-0pky">~80</td>
    <td class="tg-0pky">Generate 256 bit ECC key pair</td>
  </tr>
  <tr>
    <td class="tg-c3ow">Encryption </td>
    <td class="tg-0pky">RSA</td>
    <td class="tg-0pky">~30</td>
    <td class="tg-0pky">~45</td>
    <td class="tg-0pky">Encrypt 127 bytes</td>
  </tr>
  <tr>
    <td class="tg-c3ow">Decryption</td>
    <td class="tg-0pky">RSA</td>
    <td class="tg-0pky">~310</td>
    <td class="tg-0pky">~320</td>
    <td class="tg-0pky">Decrypt 127 bytes</td>
  </tr>
  <tr>
    <td class="tg-c3ow">Key derivation</td>
    <td class="tg-0pky">PRF as per TLS v1.2 </td>
    <td class="tg-0pky">~135</td>
    <td class="tg-0pky">~150</td>
    <td class="tg-0pky"></td>
  </tr>
  <tr>
    <td class="tg-c3ow">Hash calculation</td>
    <td class="tg-0pky">SHA256</td>
    <td class="tg-0pky">~12 Kbyte/s</td>
    <td class="tg-0pky">~11 Kbyte/s</td>
    <td class="tg-0pky">In blocks of 1280 bytes</td>
  </tr>
  <tr>
    <td class="tg-c3ow">Write Data</td>
    <td class="tg-0pky">N/A</td>
    <td class="tg-0pky">18</td>
    <td class="tg-0pky">-</td>
    <td class="tg-0pky">100 bytes</td>
  </tr>
  <tr>
    <td class="tg-c3ow">Read Data</td>
    <td class="tg-0pky">N/A</td>
    <td class="tg-0pky">9</td>
    <td class="tg-0pky">-</td>
    <td class="tg-0pky">100 bytes</td>
  </tr>
</table>

<sup>1</sup> Minimum Execution of the entire sequence in milli seconds, except the External World timings

<sup>2</sup> RSA key pair generation performance is not predictable and typically have a variation in performance. This could be significantly higher or lower as the one specified in the table which is an average value over collected samples

## OPTIGA Trust M3

<table class="tg">
  <tr>
    <th class="tg-fymr">Scheme</th>
    <th class="tg-fymr">Algorithm</th>
    <th class="tg-fymr">Performance in ms<sup>1</sup></th>
    <th class="tg-fymr">Performance with Shielded Connection in ms<sup>1</sup></th>
    <th class="tg-fymr">Notes</th>
  </tr>
  <tr>
    <td class="tg-c3ow" rowspan="2">Calcualte Signature</td>
    <td class="tg-0pky">RSA</td>
    <td class="tg-0pky">~310</td>
    <td class="tg-0pky">~320</td>
    <td class="tg-0pky" rowspan="4">Doesn't include message hashing before calling a toolbox funciton</td>
  </tr>
  <tr>
    <td class="tg-0pky">ECDSA</td>
    <td class="tg-0pky">~65</td>
    <td class="tg-0pky">~70</td>
  </tr>
  <tr>
    <td class="tg-c3ow" rowspan="2">Verify signature</td>
    <td class="tg-0pky">RSA</td>
    <td class="tg-0pky">~40</td>
    <td class="tg-0pky">~50</td>
  </tr>
  <tr>
    <td class="tg-0pky">ECDSA</td>
    <td class="tg-0pky">~85</td>
    <td class="tg-0pky">~95</td>
  </tr>
  <tr>
    <td class="tg-0pky">Diffie-Hellman key agreement</td>
    <td class="tg-0pky">ECC</td>
    <td class="tg-0pky">~55</td>
    <td class="tg-0pky">~60</td>
    <td class="tg-0pky">Based on ephemeral key pair</td>
  </tr>
  <tr>
    <td class="tg-c3ow" rowspan="2">Key pair generation </td>
    <td class="tg-0pky">RSA</td>
    <td class="tg-0pky">~2900<sup>2</sup></td>
    <td class="tg-0pky">~2910</td>
    <td class="tg-0pky">Generate 2048 bit RSA key pair</td>
  </tr>
  <tr>
    <td class="tg-0pky">ECC</td>
    <td class="tg-0pky">~55</td>
    <td class="tg-0pky">~60</td>
    <td class="tg-0pky">Generate 256 bit ECC key pair in session</td>
  </tr>
  <tr>
    <td class="tg-c3ow">Encryption </td>
    <td class="tg-0pky">RSA</td>
    <td class="tg-0pky">~40</td>
    <td class="tg-0pky">~50</td>
    <td class="tg-0pky">Encrypt 127 bytes</td>
  </tr>
  <tr>
    <td class="tg-c3ow">Decryption</td>
    <td class="tg-0pky">RSA</td>
    <td class="tg-0pky">~315</td>
    <td class="tg-0pky">~325</td>
    <td class="tg-0pky">Decrypt 127 bytes</td>
  </tr>
  <tr>
    <td class="tg-c3ow">Encryption </td>
    <td class="tg-0pky">AES-128</td>
    <td class="tg-0pky">~28</td>
    <td class="tg-0pky">~35</td>
    <td class="tg-0pky">Encrypt 256 bytes</td>
  </tr>
  <tr>
    <td class="tg-c3ow">Decryption</td>
    <td class="tg-0pky">AES-128</td>
    <td class="tg-0pky">~35</td>
    <td class="tg-0pky">~42</td>
    <td class="tg-0pky">Decrypt 256 bytes</td>
  </tr>
  <tr>
    <td class="tg-c3ow">Key derivation</td>
    <td class="tg-0pky">PRF as per TLS v1.2 </td>
    <td class="tg-0pky">~135</td>
    <td class="tg-0pky">~150</td>
    <td class="tg-0pky">To derive a key of 40 bytes; Shared secret (32 bytes) from session context and; The input key derivation data size is 48 bytes</td>
  </tr>
  <tr>
    <td class="tg-c3ow">Key derivation</td>
    <td class="tg-0pky">HKDF with SHA256 </td>
    <td class="tg-0pky">~130</td>
    <td class="tg-0pky">~135</td>
    <td class="tg-0pky">Using a pre-shared secret from a data object</td>
  </tr>
  <tr>
    <td class="tg-c3ow">HMAC</td>
    <td class="tg-0pky">HMAC with SHA256  </td>
    <td class="tg-0pky">~90</td>
    <td class="tg-0pky">~95</td>
    <td class="tg-0pky">Using a pre-shared secret from a data object and 128 bytes of input data</td>
  </tr>
  <tr>
    <td class="tg-c3ow">Hash calculation</td>
    <td class="tg-0pky">SHA256</td>
    <td class="tg-0pky">~15 Kbyte/s</td>
    <td class="tg-0pky">~14 Kbyte/s</td>
    <td class="tg-0pky">In blocks of 1280 bytes</td>
  </tr>
  <tr>
    <td class="tg-c3ow">Write Data</td>
    <td class="tg-0pky">N/A</td>
    <td class="tg-0pky">18</td>
    <td class="tg-0pky">-</td>
    <td class="tg-0pky">100 bytes</td>
  </tr>
  <tr>
    <td class="tg-c3ow">Read Data</td>
    <td class="tg-0pky">N/A</td>
    <td class="tg-0pky">9</td>
    <td class="tg-0pky">-</td>
    <td class="tg-0pky">100 bytes</td>
  </tr>
</table>

<sup>1</sup> Minimum Execution of the entire sequence in milli seconds, except the External World timings

<sup>2</sup> RSA key pair generation performance is not predictable and typically have a variation in performance. This could be significantly higher or lower as the one specified in the table which is an average value over collected samples
