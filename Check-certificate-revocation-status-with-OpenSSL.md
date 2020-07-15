### Certificates
```
# X.509 certificate extension for CA
# The CA should have critical key usage crl signing and extended key usage OCSP signing.
cat > ca.ext << EOF
subjectKeyIdentifier=hash
authorityKeyIdentifier=keyid,issuer
basicConstraints=critical,CA:TRUE
keyUsage=critical,keyCertSign,cRLSign,digitalSignature
extendedKeyUsage=critical,OCSPSigning
EOF

# X.509 certificate extension for end entity
cat > ee.ext << EOF
subjectKeyIdentifier=hash
authorityKeyIdentifier=keyid,issuer
EOF

openssl genpkey -algorithm rsa -pkeyopt rsa_keygen_bits:2048 -pkeyopt rsa_keygen_pubexp:65537 -out ca.key
openssl req -new -key ca.key -subj "/CN=ca" -sha256 -out ca.csr
openssl x509 -extfile ca.ext -req -CAcreateserial -in ca.csr -sha256 -signkey ca.key -out ca.cer

openssl genpkey -algorithm rsa -pkeyopt rsa_keygen_bits:2048 -pkeyopt rsa_keygen_pubexp:65537 -out valid.key
openssl req -new -key valid.key -subj "/CN=valid" -sha256 -out valid.csr
openssl x509 -extfile ee.ext -req -CAcreateserial -in valid.csr -sha256 -CA ca.cer -CAkey ca.key -out valid.cer

openssl genpkey -algorithm rsa -pkeyopt rsa_keygen_bits:2048 -pkeyopt rsa_keygen_pubexp:65537 -out revoked.key
openssl req -new -key revoked.key -subj "/CN=revoked" -sha256 -out revoked.csr
openssl x509 -extfile ee.ext -req -CAcreateserial -in revoked.csr -sha256 -CA ca.cer -CAkey ca.key -out revoked.cer
```

### CRL (Certificate Revocation List)
```
touch index

cat > openssl.cnf << EOF
[crl]
database = index
EOF

# Revoke certificate, and store the revocation status into index
openssl ca -config openssl.cnf -name crl -revoke revoked.cer -cert ca.cer -keyfile ca.key -crl_reason superseded -md sha256

# The status info for revoked.cer in index
cat index
R	200813034252Z	200714034259Z,superseded	06E1A7326485827C7D43F311CA03D1F968773FCD	unknown	/CN=revoked

# Generate CRL
openssl ca -config openssl.cnf -name crl -gencrl -cert ca.cer -keyfile ca.key -md sha256 -crldays 365 -out ca.crl

# Display CRL
openssl crl -text -in ca.crl
Certificate Revocation List (CRL):
        Version 2 (0x1)
        Signature Algorithm: sha256WithRSAEncryption
        Issuer: CN = ca
        Last Update: Jul 14 03:42:59 2020 GMT
        Next Update: Jul 14 03:42:59 2021 GMT
Revoked Certificates:
    Serial Number: 06E1A7326485827C7D43F311CA03D1F968773FCD
        Revocation Date: Jul 14 03:42:59 2020 GMT
        CRL entry extensions:
            X509v3 CRL Reason Code: 
                Superseded
    Signature Algorithm: sha256WithRSAEncryption
         b3:40:0b:69:54:a2:80:4a:45:10:28:fe:26:89:e9:55:13:4f:
         c1:5c:6f:d4:88:42:49:ba:85:41:53:64:8a:25:d2:6f:03:14:
         21:56:39:d9:ef:5f:b9:23:ad:dd:90:a4:3e:84:32:bc:f2:76:
         db:f0:fa:eb:16:68:9e:89:62:6f:ac:50:84:e4:ad:b3:3d:fe:
         a6:6d:0a:2e:cf:ab:e9:2a:df:46:30:a5:38:7e:14:38:76:66:
         6e:17:dd:ec:f8:fc:af:66:82:2e:dc:06:43:cf:17:66:7a:2c:
         d8:6b:d4:98:19:06:81:6d:dd:5d:77:46:79:00:f4:c6:4f:35:
         ab:46:a0:4a:0f:ae:b2:03:08:e2:9e:5e:65:89:2e:d0:3d:f6:
         79:9d:3c:97:cd:ec:2c:d2:5c:04:22:8c:3b:80:78:eb:5a:c2:
         80:b3:55:70:ae:d8:c3:af:be:c8:61:8f:12:0a:ff:a3:4d:2c:
         d5:26:0e:62:e8:46:c4:82:a2:74:b4:09:d0:59:0e:15:a2:39:
         95:fb:98:1d:36:33:3a:56:37:ed:4c:bb:82:73:f7:72:48:22:
         2f:29:89:ff:84:9a:5e:6e:3a:b7:a6:1f:da:7a:8c:e9:9e:a2:
         f8:05:9e:b2:8f:05:ed:3a:b5:fd:ac:46:1f:3a:72:44:a8:f5:
         67:b7:bb:48
-----BEGIN X509 CRL-----
MIIBjDB2AgEBMA0GCSqGSIb3DQEBCwUAMA0xCzAJBgNVBAMMAmNhFw0yMDA3MTQw
MzQyNTlaFw0yMTA3MTQwMzQyNTlaMDUwMwIUBuGnMmSFgnx9Q/MRygPR+Wh3P80X
DTIwMDcxNDAzNDI1OVowDDAKBgNVHRUEAwoBBDANBgkqhkiG9w0BAQsFAAOCAQEA
s0ALaVSigEpFECj+JonpVRNPwVxv1IhCSbqFQVNkiiXSbwMUIVY52e9fuSOt3ZCk
PoQyvPJ22/D66xZonolib6xQhOStsz3+pm0KLs+r6SrfRjClOH4UOHZmbhfd7Pj8
r2aCLtwGQ88XZnos2GvUmBkGgW3dXXdGeQD0xk81q0agSg+usgMI4p5eZYku0D32
eZ08l83sLNJcBCKMO4B461rCgLNVcK7Yw6++yGGPEgr/o00s1SYOYuhGxIKidLQJ
0FkOFaI5lfuYHTYzOlY37Uy7gnP3ckgiLymJ/4SaXm46t6Yf2nqM6Z6i+AWeso8F
7Tq1/axGHzpyRKj1Z7e7SA==
-----END X509 CRL-----

# Merge ca.cer and ca.crl into a single file
cat ca.cer ca.crl > ca

# Verify valid certificate
openssl verify -crl_check -CAfile ca valid.cer
valid.cer: OK

# Verify revoked certificate
# The status is revoked
openssl verify -crl_check -CAfile ca revoked.cer 
CN = revoked
error 23 at 0 depth lookup: certificate revoked
error revoked.cer: verification failed
```

### OCSP (Online Certificate Status Protocol)
```
# Start OCSP responder
openssl ocsp -index index -rmd sha256 -CA ca.cer -rsigner ca.cer -rkey ca.key -port 8444 -text

# Request revocation status for revoked certificate
# The status is revoked
openssl ocsp -sha256 -issuer ca.cer -cert revoked.cer -url http://localhost:8444
Response verify OK
revoked.cer: revoked
	This Update: Jul 14 12:05:47 2020 GMT
	Reason: superseded
	Revocation Time: Jul 14 03:42:59 2020 GMT

# OCSP request and response
OCSP Request Data:
    Version: 1 (0x0)
    Requestor List:
        Certificate ID:
          Hash Algorithm: sha256
          Issuer Name Hash: 6D55A0A38E5290F86E181E6A9C8E91F3AA5EE0E0CA89D5B77FFF149591933271
          Issuer Key Hash: B8E5F40879373A7FCC8E0598BB7543DD15F723259E4CCF9DD410BB42997A70BC
          Serial Number: 06E1A7326485827C7D43F311CA03D1F968773FCD
    Request Extensions:
        OCSP Nonce: 
            0410058E10899D6B5C00898AA63D65347E51
OCSP Response Data:
    OCSP Response Status: successful (0x0)
    Response Type: Basic OCSP Response
    Version: 1 (0x0)
    Responder Id: CN = ca
    Produced At: Jul 14 12:05:47 2020 GMT
    Responses:
    Certificate ID:
      Hash Algorithm: sha256
      Issuer Name Hash: 6D55A0A38E5290F86E181E6A9C8E91F3AA5EE0E0CA89D5B77FFF149591933271
      Issuer Key Hash: B8E5F40879373A7FCC8E0598BB7543DD15F723259E4CCF9DD410BB42997A70BC
      Serial Number: 06E1A7326485827C7D43F311CA03D1F968773FCD
    Cert Status: revoked
    Revocation Time: Jul 14 03:42:59 2020 GMT
    Revocation Reason: superseded (0x4)
    This Update: Jul 14 12:05:47 2020 GMT

    Response Extensions:
        OCSP Nonce: 
            0410058E10899D6B5C00898AA63D65347E51
    Signature Algorithm: sha256WithRSAEncryption
         8d:9d:c0:29:bf:66:31:33:e1:d6:79:82:a8:0e:d9:f7:27:29:
         db:8c:73:b8:88:7e:bd:be:3d:9a:0b:8d:47:79:5f:11:63:ca:
         54:8c:36:23:02:6f:93:00:54:33:29:e8:64:3f:1a:e7:2c:6c:
         96:3d:59:05:9c:8e:49:be:c3:b7:d1:f5:85:d4:02:ed:ce:74:
         21:1d:c8:13:c1:d8:5f:b2:c5:42:bd:a5:02:45:82:35:fc:32:
         2a:13:cf:df:1d:d4:67:99:90:87:dc:a7:ec:cf:48:a8:42:4f:
         05:6d:0b:4e:b4:43:cc:a5:1d:73:57:5b:37:ca:fc:ee:ea:88:
         9a:38:b5:56:5c:54:98:8f:2f:db:f8:cc:ec:1b:c8:96:75:43:
         b5:58:a8:29:19:56:ff:bf:11:bd:bb:fc:8d:50:66:ac:2c:47:
         11:6e:43:84:62:94:8e:34:30:5b:b6:5d:67:61:50:a2:00:3c:
         7a:96:a7:08:14:12:05:15:11:a0:20:00:62:7c:0b:ea:48:6b:
         6f:a5:06:a7:5a:af:4e:7c:d3:40:c2:44:8e:21:f3:6c:77:66:
         48:ec:ea:70:6b:27:82:f2:6b:45:7c:01:8a:b0:af:4a:87:e0:
         10:65:f2:ed:fa:26:4a:92:d4:24:e0:1f:1d:e6:dd:7a:ce:04:
         21:05:a5:0c
Certificate:
...

# Request revocation status for valid certificate
# The status is unkown due to the certificate is not in the database (exactly, index file)
openssl ocsp -sha256 -issuer ca.cer -cert valid.cer -url http://localhost:8444
Response verify OK
valid.cer: unknown
	This Update: Jul 14 12:09:42 2020 GMT

# Add valid.cer to index by manual
echo -e "V\t20300101000000Z\t\t`openssl x509 -noout -serial -in valid.cer | sed 's/.*=//'`\tunknown\t/CN=valid" >> index

# The updated index file
cat index
R	200813034252Z	200714034259Z,superseded	06E1A7326485827C7D43F311CA03D1F968773FCD	unknown	/CN=revoked
V	300714034259Z		06E1A7326485827C7D43F311CA03D1F968773FCC	unknown	/CN=valid

# Re-request revocation status for valid certificate
# The status is good now
openssl ocsp -sha256 -issuer ca.cer -cert valid.cer -url http://localhost:8444
Response verify OK
valid.cer: good
	This Update: Jul 14 12:14:19 2020 GMT
```
