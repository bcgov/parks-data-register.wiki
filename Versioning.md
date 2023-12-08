### # Versioning a Record

Dec 2023:
Whenever a record gets saved after editing (minor/major/repealed), the record's updateDate field is updated with the current timestamp. The next time the record is edited and saved, the API can check the admin's updateDate with the one in the database. If the two match, then no changes have been made to the record while the admin was making edits. If they do not match, then someone else has saved a record intermediately and the admin's local version of the record may be out of date. They will have to pull from the database again before saving their changes to ensure their changes are up to date.

![image](https://github.com/bcgov/parks-data-register/assets/38668130/9fd32967-b262-4443-9e2f-ad7142d180b8)


We can use the updateDate field to enforce some simple chronological versioning on our records. If we provide the version with the payload, the API can conditionally perform its PUT actions if the version provided is correct, otherwise return 400.

API PUT operations should require the version in the payload in the form of a lastVersionDate property. For the PUT to be successful, the lastVersionDate provided must equal the updateDate property on the existing established protected area record in the database. Upon finishing a successful put, the updateDate is updated to the current timestamp.