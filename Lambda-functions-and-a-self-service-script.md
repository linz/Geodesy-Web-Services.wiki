
## Generic Information of Lambda Function and scripts

| path | Functions Name (known by AWS) |Description |
| --- | ---- | ---- |
| [geodesymltositelog_lambda.py](https://github.com/linz/GeodesyMLConverter/blob/master/aws/auscors-sitelogs-terraform/modules/lambda/geodesymltositelog_lambda.py) | sitelogdev-lambda-dev | Converting any newly created sitelog into text-syntax sitelog, writes them to Output Bucket |
| [fetch_site_logs_from_ftp_sites.py](https://github.com/linz/GeodesyMLConverter/blob/master/fetch_site_logs_from_ftp_sites.py)  | sitelogdev-fetch-from-ftp-sites-lambda-dev | Copying new text-syntax Sitelog files to Incoming S3 Bucket |
| [ingest_text_site_log_lambda.py](https://github.com/linz/GeodesyMLConverter/blob/master/aws/auscors-sitelogs-terraform/modules/lambda/ingest_text_site_log_lambda.py) | sitelogdev-ingest-incoming-lambda-dev | Triggered by S3 updates, the function transform the Text-Syntax into XML-Syntax, and also submit to Web Services|
| upload_sitelog.sh | bash scripts | If you have a XML-syntax sitelog, use this script to upload the XML directly to WebService API |
| [import_site_logs_from_ftp_sites.py](https://github.com/linz/GeodesyMLConverter/blob/master/import_site_logs_from_ftp_sites.py) | bash scripts | If you have a group of Text-Syntax sitelog files, and you have access to S3 bucket(either by AWS Cred or by assuming AWS role), you can use it |

# More details

## Concurrency
The concurrency of ingest_text_site_log_lambda is limited to 2, while all other functions doesn't have a concurrency limit.

## About fetch_site_logs_from_ftp_sites

could only be used to fetch logs for GNSS Sites that exist in Web Services, but it will do conditional update based on the Date string of last modified date.

Trigger: Clock (daily)

Read Data: WebServices (Date string/fourCharacterId)

Read Data: FTP (IGS and GeoNet)

## About import_site_logs_from_ftp_sites
Trigger: One-off action by user

Read Data: User-provided whitelist

Read Data: FTP (IGS and GeoNet)

Could be used to create or overwrite the existing sitelog. It only check against the Site Whitelist provided by the end-user. (That's why it is privileged actions, the user must gain AWS Credentials or assumeroles)
