In order for Run Registry to access the Offline DQMGUI, it will need a CERN Grid certificate. While, in principle, a personal certificate would work, it's better that you request it from the `cmsrr` service account, which was made explicitly for this reason.

1. Go [here](https://ca.cern.ch/ca/user/Request.aspx?template=EE2Robot) and login as `cmsrr`. 
2. Create a new certificate, with some password. You will end up with a `myCertificate.p12` file.
3. Download the file and run:
   ```bash
   openssl pkcs12 -in myCertificate.p12 -nodes -nocerts -out $HOME/.globus/userkey_rr.pem  # You will be asked for the password you set before
   openssl pkcs12 -in myCertificate.p12 -clcerts -nokeys -out $HOME/.globus/usercert_rr.pem  # You will be asked for the password you set before
   ```
