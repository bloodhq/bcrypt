# blood-bcrypt

bcrypt password hashes for Blood. It reads and writes the same hashes as Go's `golang.org/x/crypto/bcrypt`, needs no capabilities and has no dependencies.

```blood
let salt: Vec<u8> = /* 16 random bytes */
let kept = bcrypt.hash("password", salt, 10)?
assert bcrypt.verify(kept, "password")
```

The caller makes the salt, so the package doesn't need `Random`.

`hash` fails with a `bcrypt.Error`:

- `BadCost` when the cost is below 4 or above 31
- `BadSalt` when the salt isn't 16 bytes
- `PasswordTooLong` when the password is over 72 bytes (`bcrypt.MAX_PASSWORD`)

`verify` returns `false` for a malformed hash. It reads only the first 72 bytes of the password, as Go does.

It comes from BloodBase. The algorithm and its tables follow Go's package; see LICENSE.
