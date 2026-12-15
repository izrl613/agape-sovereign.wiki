<!-- AUTO-GENERATED — do not edit directly -->

# Authentication System

_Generated on 2026-12-15 06:53 UTC_

Agape Sovereign supports two authentication paths:

## 1. Google Sign-In (Federated Identity)

Uses Firebase Authentication with Google OAuth 2.0.
Implemented in `src/AuthContext.tsx` via `loginWithGoogle()`.

## 2. Passkey / WebAuthn (FIDO2)

Device-bound cryptographic authentication. No password required.

### Registration flow
```
Client                        Server (/api/auth)
  │ POST /register-options ──► │  (requires Bearer token)
  │ ◄── PublicKeyCredentialCreationOptions
  │ navigator.credentials.create()
  │ POST /verify-registration ► │
  │ ◄── { verified, token }     │
  │ signInWithCustomToken()      │
```

### Login flow
```
Client                        Server (/api/auth)
  │ POST /login-options ──────► │  (email or reauth:true)
  │ ◄── PublicKeyCredentialRequestOptions
  │ navigator.credentials.get()
  │ POST /verify-login ────────► │
  │ ◄── { verified, token }      │
  │ signInWithCustomToken()       │
```

### Resident-key / reauth mode

Send `{ reauth: true }` to `/login-options` (no email required).
The server returns discoverable-credential options.
The user identity is resolved from the `userHandle` in the assertion response.

### Key files

| File | Purpose |
|------|---------|
| `src/AuthContext.tsx` | `bindPasskey()` and `loginWithPasskey()` client logic |
| `functions/src/auth.ts` | Cloud Function — all WebAuthn API endpoints |
| `src/components/auth/PasskeySetupFlow.tsx` | Setup UI — calls `AuthContext.bindPasskey` |
| `src/components/auth/PasskeySetupPrompt.tsx` | Post-login onboarding prompt |
| `firestore.rules` | `passkeyCredentials` subcollection rules |
