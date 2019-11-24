Welcome to the Jhaddix-recon-methodology wiki!

1. Look for ASN
https://bgp.he.net/ (Copy paste the asn and create new file run bgp.sh to have only numbers in the new file (bash bgp.sh newfilename)
or
Download asnlookup and install (python3 asnlookup.py -o aol)
2. Find root domains for target using amass intel  (amass intel -asn 1234,5432,6778
3. Find aquisitions for all root domains which increases the scope
https://www.crunchbase.com/
4. Using amass enum get all http and https subdomains which are live using sslscrape
5. Take screenshot ( Aqautone , Eyewitness, Gowitness)
6. Check for interesting endpoints and bruteforce using ffuf tool with wordlist
7. Add those to burpsuite and do spidering and check if any interesting endpoints are there.

