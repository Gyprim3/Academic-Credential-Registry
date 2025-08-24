# Academic Credential Registry

A decentralized smart contract system for issuing, managing, and verifying educational credentials on the Stacks blockchain. This system enables institutions to issue tamper-proof digital diplomas and certificates while allowing employers and other parties to verify their authenticity.

## Features

- **Institution Registration**: Educational institutions can register and manage their profiles
- **Accreditor Management**: Authorized bodies can issue credentials on behalf of institutions  
- **Credential Issuance**: Digital diplomas and certificates with immutable records
- **Verification System**: Instant verification of credential authenticity
- **Decentralized Trust**: No central authority required for verification

## Smart Contract Functions

### Public Functions
- `register-institution`: Register an educational institution
- `register-accreditor`: Register as an authorized credential issuer
- `issue-credential`: Issue a new academic credential
- `verify-credential`: Verify a credential (institution admin only)

### Read-Only Functions
- `get-institution-info`: Retrieve institution details
- `get-credential`: Get specific credential information
- `get-accreditor`: Get accreditor information
- `get-credential-count`: Get total credentials issued by institution

## Usage

Deploy the contract to Stacks blockchain and interact through Clarity-compatible wallets or applications.

## License

MIT License
\`\`\`

```clarity file="supply-chain-authenticity/contracts/product-tracker.clar"
;; Supply Chain Authenticity Tracker
;; A blockchain system for tracking product authenticity and supply chain provenance

;; Data maps
(define-map manufacturers
  { manufacturer-id: (string-utf8 25) }
  { 
    owner: principal,
    company-name: (string-utf8 100),
    industry-sector: (string-utf8 50),
    registration-year: uint,
    certification-level: uint
  }
)

(define-map products
  { manufacturer-id: (string-utf8 25), product-id: uint }
  {
    product-name: (string-utf8 100),
    manufacturing-authority: principal,
    production-date: uint,
    batch-number: (string-utf8 50),
    quality-notes: (string-utf8 300),
    authenticated: bool
  }
)

(define-map inspectors
  { inspector: principal }
  {
    agency-name: (string-utf8 100),
    licensed: bool,
    license-expiry: uint
  }
)

(define-map product-counter
  { manufacturer-id: (string-utf8 25) }
  { count: uint }
)

;; Error codes
(define-constant ERR-NOT-AUTHORIZED (err u100))
(define-constant ERR-MANUFACTURER-EXISTS (err u101))
(define-constant ERR-MANUFACTURER-NOT-FOUND (err u102))
(define-constant ERR-NOT-OWNER (err u103))
(define-constant ERR-NOT-INSPECTOR (err u104))
(define-constant ERR-PRODUCT-NOT-FOUND (err u105))
(define-constant ERR-INVALID-INPUT (err u106))

;; Input validation
(define-private (validate-non-zero-uint (value uint))
  (> value u0)
)

(define-private (validate-year (year uint))
  (and 
    (>= year u2000) 
    (&lt;= year u2050)
  )
)

(define-private (validate-non-empty-string (value (string-utf8 300)))
  (> (len value) u0)
)

;; Manufacturer registration
(define-public (register-manufacturer 
    (manufacturer-id (string-utf8 25))
    (company-name (string-utf8 100))
    (industry-sector (string-utf8 50))
    (registration-year uint)
    (certification-level uint)
  )
  (begin
    ;; Input validation
    (asserts! (validate-non-empty-string manufacturer-id) ERR-INVALID-INPUT)
    (asserts! (validate-non-empty-string company-name) ERR-INVALID-INPUT)
    (asserts! (validate-non-empty-string industry-sector) ERR-INVALID-INPUT)
    (asserts! (validate-year registration-year) ERR-INVALID-INPUT)
    (asserts! (validate-non-zero-uint certification-level) ERR-INVALID-INPUT)
    
    ;; Check if manufacturer already exists
    (asserts! (is-none (map-get? manufacturers { manufacturer-id: manufacturer-id })) ERR-MANUFACTURER-EXISTS)
    
    ;; Save manufacturer info
    (map-set manufacturers
      { manufacturer-id: manufacturer-id }
      {
        owner: tx-sender,
        company-name: company-name,
        industry-sector: industry-sector,
        registration-year: registration-year,
        certification-level: certification-level
      }
    )
    
    ;; Initialize product counter
    (map-set product-counter
      { manufacturer-id: manufacturer-id }
      { count: u0 }
    )
    
    (ok true)
  )
)

;; Register as quality inspector
(define-public (register-inspector 
    (agency-name (string-utf8 100)) 
    (license-expiry uint)
  )
  (begin
    ;; Input validation
    (asserts! (validate-non-empty-string agency-name) ERR-INVALID-INPUT)
    (asserts! (validate-non-zero-uint license-expiry) ERR-INVALID-INPUT)
    
    ;; Register inspector
    (map-set inspectors
      { inspector: tx-sender }
      {
        agency-name: agency-name,
        licensed: false,
        license-expiry: license-expiry
      }
    )
    (ok true)
  )
)

;; Add product to supply chain
(define-public (add-product
    (manufacturer-id (string-utf8 25))
    (product-name (string-utf8 100))
    (batch-number (string-utf8 50))
    (quality-notes (string-utf8 300))
    (production-date uint)
  )
  (let (
    (validated-manufacturer-id manufacturer-id)
    (validated-product-name product-name)
    (validated-batch-number batch-number)
    (validated-quality-notes quality-notes)
    (validated-production-date production-date)
  )
    ;; Input validation
    (asserts! (validate-non-empty-string validated-manufacturer-id) ERR-INVALID-INPUT)
    (asserts! (validate-non-empty-string validated-product-name) ERR-INVALID-INPUT)
    (asserts! (validate-non-empty-string validated-batch-number) ERR-INVALID-INPUT)
    (asserts! (validate-non-zero-uint validated-production-date) ERR-INVALID-INPUT)
    
    ;; Fetch required data
    (let (
      (manufacturer (unwrap! (map-get? manufacturers { manufacturer-id: validated-manufacturer-id }) ERR-MANUFACTURER-NOT-FOUND))
      (inspector (unwrap! (map-get? inspectors { inspector: tx-sender }) ERR-NOT-INSPECTOR))
      (counter (default-to { count: u0 } (map-get? product-counter { manufacturer-id: validated-manufacturer-id })))
      (new-product-id (+ (get count counter) u1))
    )
      ;; Save the product record
      (map-set products
        { manufacturer-id: validated-manufacturer-id, product-id: new-product-id }
        {
          product-name: validated-product-name,
          manufacturing-authority: tx-sender,
          production-date: validated-production-date,
          batch-number: validated-batch-number,
          quality-notes: validated-quality-notes,
          authenticated: false
        }
      )
      
      ;; Update product counter
      (map-set product-counter
        { manufacturer-id: validated-manufacturer-id }
        { count: new-product-id }
      )
      
      (ok new-product-id)
    )
  )
)

;; Authenticate product (by manufacturer owner)
(define-public (authenticate-product
    (manufacturer-id (string-utf8 25))
    (product-id uint)
  )
  (let (
    (validated-manufacturer-id manufacturer-id)
    (validated-product-id product-id)
  )
    ;; Input validation
    (asserts! (validate-non-empty-string validated-manufacturer-id) ERR-INVALID-INPUT)
    (asserts! (validate-non-zero-uint validated-product-id) ERR-INVALID-INPUT)
    
    ;; Fetch required data
    (let (
      (manufacturer (unwrap! (map-get? manufacturers { manufacturer-id: validated-manufacturer-id }) ERR-MANUFACTURER-NOT-FOUND))
      (product (unwrap! (map-get? products { manufacturer-id: validated-manufacturer-id, product-id: validated-product-id }) ERR-PRODUCT-NOT-FOUND))
    )
      ;; Check ownership
      (asserts! (is-eq (get owner manufacturer) tx-sender) ERR-NOT-OWNER)
      
      ;; Update product authentication status
      (map-set products
        { manufacturer-id: validated-manufacturer-id, product-id: validated-product-id }
        (merge product { authenticated: true })
      )
      
      (ok true)
    )
  )
)

;; Read-only functions
(define-read-only (get-manufacturer-info (manufacturer-id (string-utf8 25)))
  (map-get? manufacturers { manufacturer-id: manufacturer-id })
)

(define-read-only (get-product (manufacturer-id (string-utf8 25)) (product-id uint))
  (map-get? products { manufacturer-id: manufacturer-id, product-id: product-id })
)

(define-read-only (get-inspector (inspector principal))
  (map-get? inspectors { inspector: inspector })
)

(define-read-only (get-product-count (manufacturer-id (string-utf8 25)))
  (get count (default-to { count: u0 } (map-get? product-counter { manufacturer-id: manufacturer-id })))
)
