# Overview

Bulk operations are supported via API calls. To establish credentials for API calls:

- Contact Fannie Mae to have a user account provisioned (such as uat.integration@somelawfirm.com)
- See QBO's [Authentication](https://github.com/quandis/qbo3-Documentation/wiki/api-overview#authentication) documentation

Once you have credentials, you can POST data to trigger QBO import routines. 

# DR Legacy Event Imports

To import data structured for Fannie Mae's older DMRS system, the endpoint is:

`/api/import/legacyevents`

To submit data to this endpoint, you will need to specify a filename ending with `.csv` or `.xlsx`, along with matching content.

## DR Legacy Events CSV Submission

Pattern:

```xml
POST https://uatfannie.quandis.io/api/import/legacyevents?PreTransform_FileName={FileName}
Content-type: text/plain; charset=UTF-8

EVENT,P001749,E0130,Foreclosure Referral Package received by Attorney,SS00005,P002886,Nationstar Mortgage LLC,660790361,2022-01-18T10:34:54,2022-01-18T10:34:54,2022-01-18T10:34:54,FA52853117,FIRMWARE,,,,,P000001,Fannie Mae,1665557617,,,,,,,,,,FL,,,,,,,,,,,,,,,,,,,,,,,P001749,22-003316,Judicial,Unknown,,,,,,,,,,,,Active,,,,,, ,, ,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,"Acme and Sons, PLLC"
```

> The full DMRS file format is supported, but the `HEADER` and `FOOTER` rows are now optional. This example skips those rows for brevity.

## Postman Collection

To test API integration via Postman, consider importing the following collection:

```json
{
	"info": {
		"name": "Fannie",
		"schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json"
	},
	"item": [
		{
			"name": Landing Page",
			"request": {
				"method": "GET",
				"header": [],
				"url": {
					"raw": ""
				}
			},
			"response": []
		},
		{
			"name": "Import Legacy Events",
			"request": {
				"method": "GET",
				"header": [],
				"url": {
					"raw": ""
				}
			},
			"response": []
		}
	],
	"auth": {
		"type": "basic",
		"basic": [
			{
				"key": "username",
				"value": "{your user name here}",
				"type": "string"
			},
			{
				"key": "password",
				"value": "{your password here}",
				"type": "string"
			}
		]
	},
}
```