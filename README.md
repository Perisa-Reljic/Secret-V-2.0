================================================================================
  SECRET V2.0
  From the series: Let Me Script You
  Author: Perisa Reljic [ ▽ Ш ]
  Script File: secret_V_2.0.py
================================================================================

1. OVERVIEW
--------------------------------------------------------------------------------
Secret V2.0 is a lightweight, zero-dependency Python command-line utility built
for Linux terminal workflows. It combines cryptographically stronger password
generation, terminal text encryption/decryption, system clipboard encryption/
decryption, and universal binary-safe file encryption/decryption inside a clean
numbered interactive menu, while preserving direct CLI subcommands.


2. WHAT IS NEW IN SECRET V2.0
--------------------------------------------------------------------------------
- Numbered Interactive Menu [0-7]:
  Clean terminal menu interface for fast everyday operation alongside direct
  CLI arguments.

- Universal Binary File Encryption & Decryption:
  Operates in raw binary mode ('rb' / 'wb'), allowing you to encrypt and
  decrypt photos (JPG, PNG, WEBP), PDFs, Office documents (DOCX, XLSX, ODT),
  archives, and plain text files without corrupting binary data.

- File Integrity Verification (SHA-256 + Version Header):
  Embeds a magic header ('LMSY_BIN_V2'), a fresh 16-byte random salt per
  encryption, and a 32-byte SHA-256 digest of the original file. Upon
  decryption, the digest is verified before writing the restored file—catching
  wrong passphrases or corrupted files immediately.

- Current-Directory-Focused File Lookup with Retry Loop:
  Operates directly on filenames inside your current working directory so you
  do not need to type long folder paths. If a file is missing or mistyped, an
  error is displayed and you are prompted to re-enter the filename cleanly.

- Cryptographically Stronger Password Generator:
  Uses Python's built-in 'secrets' module instead of 'random', with optional
  one-key copy to the Linux system clipboard.


3. REQUIREMENTS
--------------------------------------------------------------------------------
- Linux OS (tested on Ubuntu / Debian / BackBox)
- Python 3.10 or newer (uses only standard library modules)
- Optional (for clipboard features [6] and [7]):
  'xclip' or 'xsel' -> install via: sudo apt install xclip


4. INSTALLATION (RUN AS A SYSTEM COMMAND)
--------------------------------------------------------------------------------
To run Secret V2.0 from any folder without typing 'python3' or '.py':

  chmod +x secret_V_2.0.py
  sudo cp -v secret_V_2.0.py /usr/local/bin/secret

After installation, launch the interactive menu from any directory by typing:

  secret


5. INTERACTIVE MENU OPTIONS [0-7]
--------------------------------------------------------------------------------
  [1] Generate Strong Password
      Generates a secure random password (default length: 16) and optionally
      copies it to the system clipboard.

  [2] Encrypt Text (Terminal)
      Prompts for hidden text and a confirmed master passphrase, outputting a
      Base64-encoded cipher string (PBKDF2-HMAC-SHA256, 100,000 iterations).

  [3] Decrypt Text (Terminal)
      Decrypts a Base64 cipher string back to plain text using your passphrase.

  [4] Encrypt File (Photo, PDF, Office, Text...)
      Encrypts any file in the current directory into '<filename>.enc' (or a
      custom output name in the same folder).

  [5] Decrypt File
      Decrypts an encrypted file in the current directory, verifies its SHA-256
      integrity digest, and restores the original file.

  [6] Encrypt Clipboard Text
      Reads plain text from the clipboard, encrypts it, and places the cipher
      string back into the clipboard ready to paste.

  [7] Decrypt Clipboard Text
      Reads a cipher string from the clipboard, decrypts it, and places the
      plain text back into the clipboard.

  [0] Exit
      Exits Secret V2.0 cleanly.


6. DIRECT CLI USAGE (WITHOUT INTERACTIVE MENU)
--------------------------------------------------------------------------------
  secret gen [length]                      Generate a random password
  secret enc                               Encrypt text in terminal
  secret dec                               Decrypt text in terminal
  secret fenc <filename> [output_name]     Encrypt a file in current folder
  secret fdec <enc_file> [output_name]     Decrypt a file in current folder
  secret clenc                             Encrypt clipboard text
  secret cldec                             Decrypt clipboard text


7. DISCLAIMER
--------------------------------------------------------------------------------
This tool is provided for personal privacy, educational purposes, and
authorized local file/text handling. The author makes no warranties regarding
fitness for any particular purpose and assumes no responsibility for data loss,
forgotten passphrases, or misuse. Always keep backups of important files, and
store your master passphrases securely—lost passphrases cannot be recovered.
================================================================================
