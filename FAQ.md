### Q. I'm getting "Access Denied" message on s3cmd

**Answer:** If you are using the provided [S3 policies](https://github.com/tareq1988/wp-db-backup/wiki/S3-Policies) to configure your s3cmd client, you might get the **Access Denied** message. Don't worry, the client will be able to upload the files without any problem. This is done because of stricter usage policy for that user, the IAM user won't be able to list any directories outside of its assigned bucket or the assigned folder, and won't be able to delete anything either. Keeping security in mind, we restricted the user from doing anything fishy. Even though your site is hacked, the hacker won't be able to list files and delete backups.

### Q. I'm getting an error on Bedrock powered installations.

**Answer:** If you are running the script in a [bedrock](https://github.com/roots/bedrock/) based installation, you might get this error `Error: This does not seem to be a WordPress install.` if the valid WordPress path isn't provided. The `--path` parameter has to be the full path to the **wp** folder, which is: `--path=/var/www/example.com/web/wp`.