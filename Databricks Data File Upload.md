#databricks

Databricks CLI works best for uploading large files. Anything larger than 100MB is better off using the CLI to upload over the web interface.
Databricks CLI must be installed and user authenticated against the environment being used.

Grab the path for the upload destination from the web interface. Navigate to a folder in the volume. Click kebob menu and copy path.

If uploading a file use:
`databricks fs cp <local path for file> dbfs:<Databricks Upload Destination>`
if uploading a folder use:
`databricks fs cp <local path for file> dbfs:<Databricks Upload Destination> --recursive`
