Running the script with the required arguments will begin the process of adding a new custom hostname. The script will do the following:

* Ensure the user supplied hostname matches the Common Name or Alternative Name
* If its a wildcard certificate ensure the Common Names domain and the supplied hostname domain match
* Ensure the user supplied certificate and the key match
* Display the following for the supplied certificate:
* The Subject Alternate Names associated with the certificate
* When the certificate was issued
* When the certificate expires
* Display what names are associated with the current certificate
* Prompt for the user to continue once they have reviewed the details
* Return error exceptions and exit if API calls fail
* Add the new custom hostname
* Display the custom hostnames that share the same certificates on Cloudflare
