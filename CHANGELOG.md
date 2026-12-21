# Changelog

## [Released] (v3.0.0)

### 🚀 New Features
- OID4VP verification
    - OpenDID VC, SD-JWT VC (`dc+sd-jwt`), and DID-based `mso_mdoc` credentials
    - Encrypted responses (`direct_post.jwt`, ECDH-ES / A256GCM)
    - DCQL scope mapping and OID4VP configuration
- Protocol-agnostic verification API (`/api/v2/initiate`, `/api/v2/status/{sessionId}`)
- Credential status check with IETF Token Status List
- VP History records the credential format and the error code of a failed submission
- LSS API key authentication (`lss` profile)
- Admin Console
    - OID4VP policy, DCQL scope mapping, and OID4VP configuration menus
    - Server Configuration (LSS API key)
    - Administrator password policy, admin ID change, and session management
    - Search and refresh on list pages
    - API call logs and audit logs

### 🔧 Changes
- OpenDID VP and ZKP verification now run through did-verifier-sdk-server 3.0.0
- Replaced local utilities with did-common-sdk-server 3.0.0
- Added did-oid4vp-sdk-server 3.0.0
- Admin Console menu paths moved under `/opendid`
- Upgraded Node.js to 22.23.4 for the admin console build
- Updated the Dockerfile Java image to eclipse-temurin 21 (jammy)
- Admin Console APIs require a signed-in admin with access and refresh tokens. The sign-in state is shared across browser tabs
- Only ROOT admins can register, change, or delete admin accounts
- Logout revokes the session and is recorded in the audit log. Deletion audit logs record the admin login ID, and audit log targets use consistent names
- Certificate VC delivery from the TA during enrollment and the Demo server's policy lookup do not need an admin session
- Updated the API workflow diagram (OID4VP and P311), the proof response and registration guide, and the admin guide

### 🐛 Bug Fixes
- ZKP proof verification checks the verification result, uses the nonce stored on the server, and rejects empty identifiers (did-zkp-sdk-server 2.0.1)
- Keep predicate `pType`/`pValue` in the ZKP proof request profile
- Fixed the Dockerfile to run the 3.0.0 jar
- Fixed a typo in the SSRVVRF00607 error message
- E2E decryption no longer fails intermittently: did-crypto-sdk-server 3.0.0 keeps the ECDH shared secret at 32 bytes
- Admin Console
    - Corrected the Process auth type values, and JSON Preview masks the key
    - Sign-in fields are validated with English messages, and the sign-in controls stay inside the login card
    - Password policy settings reject decimal values
    - Non-ROOT admins cannot open the admin registration page
    - Lists keep a fixed row height and show '-' for empty cells
    - Read-only fields show no text cursor or focus highlight

## [Released] (v2.0.0)

## v2.0.0 (2025-05-30)
- Admin Console
    - ZKP policy Management
    - Adjusted some menu positions
- Added functionality for ZKP ProofRequest verification
- Support for Besu blockchain

### 🚀 New Features
- Admin Console
    - Verifier Management
    - VP Policy Management
    - VP History
    - Admin Management 
- Removed hardcoded logic and sample data from Verifier Server through Admin Console
  - Removed hardcoded YAML configuration values
  - Removed sample data previously embedded in Java source code

## v1.0.0 (2024-10-18)

### 🚀 New Features
- Verifier Server
- Verifying VP