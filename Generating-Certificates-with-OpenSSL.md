This is a simple doc on generating certificates with OpenSSL.
It focus on three different certificate types, exactly the classic RSA and ECDSA and the relative new RSASSA-PSS.
It generates a CA and an end entity (EE) certificate for each type.
The content is straightforward and concise: Commands with comments.

Please note that the commands on different certificate types are quite similar.
Especially, the private key generation on different algorithms just uses tool `genpkey`, though some algorithms (e.g. `RSA`) have their own tool (e.g. `genrsa`).
This is deliberate. In further development, these commands could be abstracted as a single common certificate generation facility.

### RSA certificates
```
# Generate RSA private key for CA
# The key size is 2048; the exponent is 65537
openssl genpkey -algorithm rsa -pkeyopt rsa_keygen_bits:2048 -pkeyopt rsa_keygen_pubexp:65537 -out CA.priKey

# Generate self-signed RSA CA
openssl req -x509 -new -days 3650 -key CA.priKey -subj "/CN=CA" -sha256 -out CA.cer

# Generate RSA private key for EE
openssl genpkey -algorithm rsa -pkeyopt rsa_keygen_bits:2048 -pkeyopt rsa_keygen_pubexp:65537 -out EE.priKey

# Generate certificate signing request for RSA EE
openssl req -new -key EE.priKey -subj "/CN=EE" -sha256 -out EE.csr

# Generate RSA EE based on the above CSR, and sign it with the above RSA CA
openssl x509 -req -CAcreateserial -days 3650 -in EE.csr -sha256 -CA CA.cer -CAkey CA.priKey -out EE.cer
```

### ECDSA certificates
These commands and options are quit similar to those in section `RSA certificates`.
The main difference is the private key generation.

```
# Generate EC private key for CA
# The named curve is P-256 in NIST (or prime256v1 in ANSI X9.62, or secp256r1 in SECG)
openssl genpkey -algorithm ec -pkeyopt ec_paramgen_curve:P-256 -pkeyopt ec_param_enc:named_curve -out CA.priKey

# Generate self-signed ECDSA CA
openssl req -x509 -new -days 3650 -key CA.priKey -subj "/CN=CA" -sha256 -out CA.cer

# Generate EC private key for EE
openssl genpkey -algorithm ec -pkeyopt ec_paramgen_curve:P-256 -pkeyopt ec_param_enc:named_curve -out EE.priKey

# Generate certificate signing request for ECDSA EE
openssl req -new -key EE.priKey -subj "/CN=EE" -sha256 -out EE.csr

# Generate ECDSA EE based on the above CSR, and sign it with the above ECDSA CA
openssl x509 -req -CAcreateserial -days 3650 -in EE.csr -sha256 -CA CA.cer -CAkey CA.priKey -out EE.cer
```

### RSASSA-PSS certificates
These commands and options are almost the same as those in section `RSA certificates`.
The only difference is the public key algorithm, of course rsa-pss here.

```
# Generate RSASSA-PSS private key for CA
# The key size is 2048; the exponent is 65537
openssl genpkey -algorithm rsa-pss -pkeyopt rsa_keygen_bits:2048 -pkeyopt rsa_keygen_pubexp:65537 -out CA.priKey

# Generate self-signed RSASSA-PSS CA
openssl req -x509 -new -days 3650 -key CA.priKey -subj "/CN=CA" -sha256 -out CA.cer

# Generate RSASSA-PSS private key for EE
openssl genpkey -algorithm rsa-pss -pkeyopt rsa_keygen_bits:2048 -pkeyopt rsa_keygen_pubexp:65537 -out EE.priKey

# Generate certificate signing request for RSASSA-PSS EE
openssl req -new -key EE.priKey -subj "/CN=EE" -sha256 -out EE.csr

# Generate RSASSA-PSS EE based on the above CSR, and sign it with the above RSASSA-PSS CA
openssl x509 -req -CAcreateserial -days 3650 -in EE.csr -sha256 -CA CA.cer -CAkey CA.priKey -out EE.cer
```