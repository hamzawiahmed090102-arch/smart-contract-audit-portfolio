# PuppyRaffle Audit Report

## [H-1] Reentrancy in `refund`
**Impact:** Attacker can drain funds.

**Description:** External call BEFORE state update.

**Mitigation:** Follow CEI pattern.

---

## [H-2] Weak randomness in `selectWinner`
**Impact:** Winner can be manipulated.

**Description:** Uses predictable on-chain values.

**Mitigation:** Use Chainlink VRF.
