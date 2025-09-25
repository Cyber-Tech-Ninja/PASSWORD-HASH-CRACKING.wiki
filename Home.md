Welcome to the PASSWORD-HASH-CRACKING wiki!
# PASSWORD-HASH-CRACKING
john --format=raw-md5 --wordlist=/usr/share/wordlists/rockyou.txt hash.txt
john --show --format=raw-sha1 hash.txt
john --format=raw-sha256 --wordlist=/usr/share/wordlists/rockyou.txt hash1_3.txt
john --format=raw-sha512 --wordlist=/usr/share/wordlists/rockyou.txt hash.txt
hash-identifier ------to identify hash type
