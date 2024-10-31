# State‐of‐Art Document
## Project Overview
The Cryptography using DSA (Data Structures and Algorithms) project is a console-based C programming application aimed at providing a hands-on approach to cryptographic techniques. This project will focus on core cryptographic algorithms, including encryption/decryption, hashing, and digital signatures, utilizing fundamental data structures and number theory. Through modular arithmetic and prime number generation, this project not only demonstrates cryptography in action but also reinforces the application of C data structures for managing key materials and ciphertext.

## Objectives
Implement cryptographic algorithms to secure digital communications.
Apply data structures and algorithms (DSA) for efficient storage and management of cryptographic keys and data.
Enable a deep understanding of modular arithmetic, prime generation, and hashing through a C-based approach to cryptography.
## System Architecture
The project is structured around a modular architecture to manage key cryptographic functions effectively:

* Presentation Layer: Command-line interface for user interactions.
* Application Layer: Core cryptographic logic implemented in C functions, including RSA, SHA hashing, and Digital Signature algorithms.
* Data Layer: Array-based storage for cryptographic keys, ciphertexts, and hashes, allowing efficient in-memory data handling.
## Technological Stack
### Programming Language: C
* Data Structures: Arrays (for key and ciphertext storage), Linked Lists (for history logs), Stacks (for message stack processing)
* Mathematical Concepts: Modular arithmetic, prime number generation, and number-theoretic functions
* Core Functionalities
* Encryption/Decryption: Implement RSA and symmetric algorithms for message confidentiality.
* Hashing: Use SHA or MD5 hashing algorithms to ensure message integrity.
* Digital Signatures: Create and verify digital signatures to validate the authenticity of messages.
* Key Management: Generate, store, and retrieve encryption keys using an in-memory data structure.
## User Roles and Access Control
* Admin: Full control over cryptographic modules and key management.
* User: Restricted access to encryption and decryption functionalities.
## Design Considerations
* Data Security: Secure key storage and management; restricted access to sensitive cryptographic operations.
* Scalability: Modular design allows for future algorithm additions and enhancements.
* Performance Optimization: Efficient use of arrays for in-memory key storage and processing to minimize overhead.
## Database Design
Since this project is C-based, data is stored using arrays, ensuring efficient in-memory data handling.

* Key Array: Stores cryptographic keys and metadata.
* Ciphertext Array: Manages encrypted data for efficient access.
* Hash Array: Tracks hashed values for message integrity.
## Workflow and User Interactions
* User Login: Each user logs in through the command-line interface.
* Key Generation: Admin or user selects an algorithm to generate encryption keys.
* Encrypt/Decrypt: Users encrypt or decrypt messages by providing inputs, which are processed using chosen cryptographic methods.
* Hash and Verify: Hash a message to check its integrity or verify it using a digital signature.
## Security Measures
* Authentication: Simple login mechanism for restricted access.
* Role-Based Access: Defined permissions for admin and user roles to ensure controlled access.
* Data Integrity: Use of hashing to prevent data tampering and ensure message integrity.
## Testing and Quality Assurance
* Unit Tests: Test each cryptographic function (e.g., RSA encryption, SHA hashing) independently.
* Integration Tests: Validate end-to-end encryption/decryption and hashing workflows for correctness and performance.
* Stress Testing: Evaluate the performance under different data loads to ensure efficiency and reliability.
## Deployment and Future Enhancements
* Deployment: This application can be compiled and run on any C-compatible environment or through an integrated development environment (IDE) for C programming.
* Future Enhancements: Consider incorporating advanced encryption standards, integrating with file encryption for secure data transfer, and implementing a GUI for a more user-friendly experience.