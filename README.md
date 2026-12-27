# Midnight Backup: Integrity Mismatch

**Digital Forensics · Defensive · Beginner · 50 suggested points · 5–10 minutes**

A fictional IT team completed four backup transfers. Each reports `COMPLETE`. Use the trusted manifest to find the archive whose recorded SHA-256 digest differs from its expected digest.

## Evidence

- [`manifest.csv`](manifest.csv) lists each job ID, archive name, and expected SHA-256 digest.
- [`verification.csv`](verification.csv) lists the transfer status and observed SHA-256 digest for each job. The rows are in a different order.

## Play

1. Open both CSVs in a text editor or spreadsheet.
2. Match records by `job_id` and compare their full digests.
3. Submit `PKCERT{job_id_archive}` to CTF Square using the mismatched job ID and archive name in lowercase. Use the archive name exactly as shown in the CSV before lowercasing.

The files contain synthetic data. You can solve the challenge offline with a text editor or spreadsheet. The PKCERT reviewer package includes a Python 3 generator, verifier, and walkthrough.

Created by Saad Tahir and Fajar Shahzad, University of Engineering and Technology, Lahore.
