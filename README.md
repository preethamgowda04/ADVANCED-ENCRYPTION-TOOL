# ADVANCED-ENCRYPTION-TOOL

COMPANY: CODTECH IT SOLUTIONS

NAME: PREETHAM P GOWDA

INTERN ID: CTIS3264

DOMAIN: CYBER SECURITY & ETHICAL HACKING

DURATION: 6 WEEKS

MENTOR: NEELA SANTHOSH KUMAR

The Advanced Encryption Tool is a Python-based application designed to provide secure file encryption and decryption using modern cryptographic standards. This project focuses on implementing strong data protection mechanisms to help users safeguard sensitive information such as personal documents, project files, and confidential data. It demonstrates the practical use of encryption techniques commonly used in real-world cybersecurity systems and is intended for educational and authorized security purposes.

At the core of this tool is the Advanced Encryption Standard (AES) with a 256-bit key length (AES-256), which is widely recognized as one of the most secure symmetric encryption algorithms used today. AES-256 is trusted by governments and security professionals for protecting highly sensitive data. The tool uses AES in Cipher Block Chaining (CBC) mode to ensure that identical blocks of plaintext produce different ciphertext outputs, improving security against pattern-based attacks. Each encryption operation uses a randomly generated Initialization Vector (IV), adding another layer of protection and ensuring that encrypting the same file multiple times results in different encrypted outputs.

To securely derive the encryption key from a user-provided password, the tool uses the scrypt key derivation function (KDF) along with a randomly generated salt. This approach helps defend against brute-force and dictionary attacks by making password cracking computationally expensive. By combining a strong KDF with AES-256 encryption, the tool ensures that even weak passwords are significantly harder to exploit. The salt and IV are securely stored alongside the encrypted data, allowing the file to be decrypted later using the correct password.

The application supports encryption and decryption of any file type, including text files, images, PDFs, and other binary data. During encryption, the tool reads the target file in binary format, applies proper padding to match the AES block size, and produces an encrypted output file with a .enc extension. During decryption, the original file content is restored using the same password and cryptographic parameters. This makes the tool practical for real-world usage while also being simple enough for beginners to understand.

The Advanced Encryption Tool is designed with a user-friendly command-line interface, allowing users to easily choose between encryption and decryption modes. The modular structure of the code makes it easy to extend the tool with additional features such as folder encryption, password strength validation, secure file deletion, or hybrid encryption using RSA for key exchange. This flexibility makes the project suitable for learning, academic assignments, and showcasing cybersecurity skills on GitHub.

Overall, this project highlights the importance of data confidentiality and demonstrates how modern cryptographic practices can be applied in software development. It provides a hands-on learning experience for students and aspiring cybersecurity professionals by bridging theoretical cryptography concepts with practical implementation. The tool emphasizes ethical usage and should only be used to encrypt and decrypt files that the user owns or has permission to access

