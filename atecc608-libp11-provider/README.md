### Build and Start the Container

```sh
docker compose build
docker compose up -d
```

### Access the Running Container

```sh
docker compose exec libp11 /bin/bash
```

Inside the container run:

**List keys:**
```sh
p11tool --provider /usr/lib/aarch64-linux-gnu/libcryptoauth.so --list-keys
```

**Export device pubkey:**
```sh
p11tool --provider /usr/lib/aarch64-linux-gnu/libcryptoauth.so --export-pubkey "pkcs11:token=00ABC;object=device;type=private"
```

**Create a CSR:**
```sh
openssl req -provider pkcs11prov -new -key "pkcs11:serial=23FCD1CF0D2587EE;token=00ABC;object=device;type=private" -out req.pem -text -x509 -subj "/CN=Andreas Jellinghaus"
```