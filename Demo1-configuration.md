First of all, you need to add a set of configuration's values to the file **config.py**
* the OCID for compartment where you're working (COMPARTMENT_ID)
* the Object Storage namespace for your tenant
* the name of the local directory containing wav files
* the name of the local directory where json produced by OCI Speech will be downloaded

Then, you need to create an **API keys pair** and store it in the default directory on your laptop ($HOME/.oci).
For details see [here](https://docs.oracle.com/en-us/iaas/Content/API/Concepts/apisigningkey.htm) and 
[here](https://docs.oracle.com/en-us/iaas/tools/python/2.94.0/configuration.html)

