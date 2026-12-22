# ADR 0020: PIN sign-in

- Status: Proposed

## Decision
On computers with a TPM, a user can set a PIN of 4 to 12 digits that stands in for the password at the login screen, the
lock screen and PolicyKit prompts. The PIN authorises a key inside the TPM; the account password is encrypted to that key; a PAM module used
only by those two screens turns the PIN back into the password. The code is in `oculus-keyring`.

## Rationale
| Alternative | Why not |
|---|---|
| `tpm2-pkcs11` token enrolled in `systemd-homed` | homed would accept the PIN from every PAM service, `ssh` included. |
| `systemd-homed` recovery key, sealed under the PIN | With a recovery key on the account, `homectl passwd` cannot change the password without it. |

The password itself is what every later step already understands: homed opens the home, and the keyring and `pam_unix`
need nothing new.

## Consequences
- The password is stored on the computer, readable only through its TPM with the PIN. It is as strong there as the PIN
  plus the TPM's lockout. Five wrong PINs turn the PIN off until the password is used.
- The key is not bound to boot measurements.
- Remote sign-ins never accept the PIN. A lock screen that takes remote input (RDP) must use a PAM service without
  `pam_oculus_pin.so`.
- PolicyKit prompts (`/etc/pam.d/polkit-1`) accept it too, but that service is also reached from SSH (`pkttyagent`) and
  while an RDP client is connected. The module takes the argument `local-only`: it does nothing unless the parent of
  `polkit-agent-helper-1` is in a local graphical logind session and gala has not created
  `$XDG_RUNTIME_DIR/oculus-remote-client` (it does while an RDP client is connected). Anything it cannot tell counts as
  remote; the password still works.
- A password changed in System Settings keeps the PIN. After any other change, onboarding asks for it to be set up again.
