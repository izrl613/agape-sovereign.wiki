<!-- AUTO-GENERATED from functions/src — do not edit directly -->

# API Reference

_Generated from source on 2026-12-10 05:35 UTC_

## Authentication API (`/api/auth`)

| Method | Endpoint | Description |
|--------|----------|-------------|
router.get("/", (_req: Request, res: Response) => {
router.post("/register-options", authLimiter, async (req: Request, res: Response) => {
router.post("/verify-registration", strictLimiter, async (req: Request, res: Response) => {
router.post("/login-options", authLimiter, async (req: Request, res: Response) => {
router.post("/verify-login", strictLimiter, async (req: Request, res: Response) => {
router.get("/passkeys", authLimiter, async (req: Request, res: Response) => {
router.delete("/passkeys/:credentialId", strictLimiter, async (req: Request, res: Response) => {

## Auth Endpoints Detail

### POST /register-options
Returns WebAuthn registration options for a signed-in user.
Requires: `Authorization: Bearer <Firebase ID token>`, body: `{ email }`

### POST /verify-registration
Verifies the WebAuthn attestation and persists the credential.
Returns: `{ verified, token, credentialId }`

### POST /login-options
Returns WebAuthn authentication options.
- Email-based: body `{ email }` — returns `allowCredentials` for that user.
- Resident-key / reauth: body `{ reauth: true }` — returns discoverable-credential options.

### POST /verify-login
Verifies the WebAuthn assertion and returns a Firebase custom token.
Returns: `{ verified, token, credentialId }`
