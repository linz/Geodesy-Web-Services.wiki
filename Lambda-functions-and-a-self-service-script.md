


| path | Handler Name (Python FileName) | Functions Name (known by AWS) |Description |
| ---- | ---- | ---- | ---- |
| [geodesymltositelog_lambda.py](https://github.com/linz/GeodesyMLConverter/blob/master/aws/auscors-sitelogs-terraform/modules/lambda/geodesymltositelog_lambda.py) | geodesymltositelog_lambda.lambda_handler | sitelogdev-lambda-dev | Converting any newly created sitelog into text-syntax sitelog, writes them to Output Bucket |
| [fetch_site_logs_from_ftp_sites.py](https://github.com/linz/GeodesyMLConverter/blob/master/fetch_site_logs_from_ftp_sites.py)  | fetch_site_logs_from_ftp_sites.lambda_handler | sitelogdev-fetch-from-ftp-sites-lambda-dev | Copying new text-syntax Sitelog files to Incoming S3 Bucket |
| [ingest_text_site_log_lambda.py](https://github.com/linz/GeodesyMLConverter/blob/master/aws/auscors-sitelogs-terraform/modules/lambda/ingest_text_site_log_lambda.py) | ingest_text_site_log_lambda.lambda_handler | sitelogdev-ingest-incoming-lambda-dev | Write 
| upload_sitelog.sh | bash scripts | bash scripts | If you have a XML-syntax sitelog, use this script to upload the XML directly to WebService API |
| [import_site_logs_from_ftp_sites.py](https://github.com/linz/GeodesyMLConverter/blob/master/import_site_logs_from_ftp_sites.py) | bash scripts | bash scripts | If you have a group of Text-Syntax sitelog files, and you have access to S3 bucket(either by AWS Cred or by assuming AWS role), you can use it |

