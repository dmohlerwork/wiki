#databricks, #tirerack

Databricks CLI works best for uploading large files. Anything larger than 100MB is better off using the CLI to upload over the web interface.
Databricks CLI must be installed and user authenticated against the environment being used.

Grab the path for the upload destination from the web interface.

code:
`databricks fs cp <local path for file> dbfs:<Databricks Upload Destination>`
