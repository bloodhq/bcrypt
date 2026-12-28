# blood-bcrypt

bcrypt password hashes for Blood. It reads and writes the same hashes as Go's `golang.org/x/crypto/bcrypt`, needs no capabilities and has no dependencies.

```blood
let salt: Vec<u8> = /* 16 random bytes */
let kept = bcrypt.hash("password", salt, 10)
assert bcrypt.verify(kept, "password")
```

The caller makes the salt, so the package doesn't need `Random`. `bcrypt.MAX_PASSWORD` is 72 bytes: bcrypt ignores the rest of a longer password.

It comes from BloodBase. The algorithm and its tables follow Go's package; see LICENSE.
