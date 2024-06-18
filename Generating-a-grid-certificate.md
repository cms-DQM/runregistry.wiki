In order for Run Registry to access the Offline DQMGUI, it will need a CERN Grid certificate. While, in principle, a personal certificate would work, it's better that you request it from the `cmsrr` service account, which was made explicitly for this reason.

1. Go [here](https://ca.cern.ch/ca/user/Request.aspx?template=EE2Robot) and login as `cmsrr`. 
2. Create a new certificate, with some password. You will end up with a `myCertificate.p12` file.
3. Download the file and run:
   ```bash
   openssl pkcs12 -in myCertificate.p12 -nodes -nocerts -out $HOME/.globus/userkey_rr.pem  # You will be asked for the password you set before
   openssl pkcs12 -in myCertificate.p12 -clcerts -nokeys -out $HOME/.globus/usercert_rr.pem  # You will be asked for the password you set before
   ```
4. For this certificate to be granted access to CMS sites, however, you will need to go to [VOMS2](https://voms2.cern.ch:8443/voms/cms/user/home.action) with your personal account and click `Add an additional certificate`: ![image](https://github.com/cms-DQM/runregistry/assets/8612771/c1c90264-8b9d-41d9-91f6-1c7d21e471d6)

5. Attach the `usercert_rr.pem` file you generated in the previous step, and wait for it to be approved. It will take up to 6 hours for `cmsweb.cern.ch` to accept it. 

6. Go [here](https://resources.web.cern.ch/resources/Manage/Accounts/MapCertificate.aspx) and upload the `usercert_rr.pem`, in order to map it to your account.