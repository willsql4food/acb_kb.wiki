# Processing Files with Azure Data Factory

## Identify Source Service Type
* Create a _Linked Service_ specific to the __type__ of service hosting the file(s), such as:
    * Azure Blob Storage
    * Azure Fabric
    * Amazon S3
    * File Server (likley on-premises)
    * FTP / SFTP
    * Google Cloud Storage
    * Oracle Cloud Storage
    * Hadoop

* Parameterize the linked service as appropriate
    * Host / URL / connection end-point
    * Authorization (user name, security token, etc.)
    * Security key (password, secret, etc.)

> [!IMPORTANT]  
> Store ___ALL___ sensitive information as secrets in Azure Key Vault 

## Create a _Dataset_ 
* Choose the corresponding Linked Service type for the dataset
* Choose the file type:
    * Avro
    * Binary
    * Delimited Text (CSV, TSV, etc.)
    * Excel
    * JSON
    * ORC
    * Parquet
    * XML