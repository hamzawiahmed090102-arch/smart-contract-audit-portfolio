# PasswordStore Audit Report

## [H-1] Storing password on-chain is public
**Impact:** Anyone can read the password.

**Description:** All data on-chain is public. The `s_password` variable is not truly private.

**Proof of Concept:** Use `cast storage` to read slot 1.

**Mitigation:** Do not store sensitive data on-chain.

---

## [H-2] `setPassword` has no access control
**Impact:** Anyone can change the password.

**Description:** No `require(msg.sender == owner)` check.

**Mitigation:** Add access control.
