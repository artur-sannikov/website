+++
date = '2026-12-29T11:09:26+01:00'
draft = false
authors = ["Artur Sannikov"]
tags = ["rclone", "s3"]
title = 'Clean S3 Bucket with Rclone'
+++

I needed to clean an S3 bucket on Hetzner before deleting it. Turned out
to be a bit more involved than I expected. I believe it should work with
any S3 bucket, not just Hetzner's one.

## Delete Contents of S3 Bucket on Hetzner

On Hetzner console, go to Project -> Security -> S3 credentials, and
create credentials. Save them somewhere, they are shown only once.

This largely follows instructions from the official [Hetzner
documentation](https://docs.hetzner.com/storage/object-storage/getting-started/using-s3-api-tools/):

Export them as environmental variables:

```
read -s ACCESS_KEY
read -s SECRET_KEY
export ACCESS_KEY
export SECRET_KEY
```

Add `rclone` configuration. Change your region and endpoint if they are
different.

```shell
rclone config create hetzner s3 \
  provider Hetzner \
  access_key_id $ACCESS_KEY \
  secret_access_key $SECRET_KEY \
  region hel1 \
  endpoint hel1.your-objectstorage.com \
  acl private
```

It will add/update the configuration file at
`~/.config/rclone/rclone.conf`.

Export the bucket's name:

```
export BUCKET=my_bucket
```

Check what files are there:

```
rclone ls hetzner:$BUCKET | head
```

Dry run the deletion:

```shell
rclone delete --dry-run hetzner:$BUCKET
```

Now **delete for real**:

```shell
rclone delete hetzner:$BUCKET
```

`rclone delete` command does not output anything by default, but the size
of the bucket will decrease.

After that, you delete the bucket in the WebUI.

## Delete Files and Bucket in One Command

I did not test it but it should delete the files _and_ the bucket:

```shell
rclone purge --dry-run hetzner:$BUCKET
rclone purge hetzner:$BUCKET
```

See the [docs](https://rclone.org/s3/).
