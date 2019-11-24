Welcome to the Jhaddix-recon-methodology wiki!

ASN->Aquisition->Shodan->linked Discovery(Spider using burp)->Rev Whois(whoxy.com)->Dorks->ScrapeJS

1. Look for ASN
https://bgp.he.net/ (Copy paste the asn and create new file run bgp.sh to have only numbers in the new file (bash bgp.sh newfilename)
or sslScrape
Install sslScrape and provide the ip range and it will get all root domains for port 443.
sudo python3 sslScrape.py iprange
or
Download asnlookup and install (python3 asnlookup.py -o aol)
2. Find root domains for target using amass intel  (amass intel -asn 1234,5432,6778)
or simple script
for i in $(cat yahoobgp); do echo""; echo "ASN $i";echo ""; amass intel -active -asn $i;echo ""; done

3. Find aquisitions for all root domains which increases the scope
https://www.crunchbase.com/
4. Using amass enum get all http and https subdomains which are live using sslscrape
5. Take screenshot ( Aqautone , Eyewitness, Gowitness)
6. Check for interesting endpoints and bruteforce using ffuf tool with wordlist
7. Add those to burpsuite and do spidering and check if any interesting endpoints are there.

