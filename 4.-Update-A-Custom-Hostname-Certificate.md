## Update A Custom Hostname Certificate

Running the script with the required arguments will begin the update process. The script will do the following:
 
* Ensure the user supplied hostname matches the Common Name or Alternative Name
* If it’s a wildcard certificate ensure the Common Names domain and the supplied hostname domain match
* Ensure the user supplied certificate and the key match
* Display the following for the supplied certificate:
    * The Subject Alternate Names associated with the certificate
    * When the certificate was issued
    * When the certificate expires
* Display the following for current Cloudflare certificate:
    * The Subject Alternate Names associated with the certificate
    * The status of the certificate on Cloudflare
    * When the certificate was issued
    * When the certificate expires
    * When the certificate was uploaded to Cloudflare
    * The origin of the hostname
    * The Cloudflare certificate serial number
    * The hostnames that share the same certificates on Cloudflare
* Prompt for the user to continue once they have reviewed the details
* Return error exceptions and exit if API calls fail
* Get the certificate serial number of the supplied hostname
* Match all other hosts on Cloudflare with the same serial number including the supplied hostname
* Get all the matched hostnames per id
* Delete the custom hostnames by id and add the custom hostnames with new cert and key. This is done one by one