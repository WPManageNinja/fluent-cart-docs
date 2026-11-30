# S3-Compatible Storage

S3-compatible storage is cloud storage that understands the same commands as Amazon S3. Amazon S3 is Amazon's file storage service, and its way of talking to apps (its "API") became a standard. Many other companies now offer storage that speaks the same API, often at a lower price.

With **S3-compatible storage providers**, you can connect one of these services to FluentCart by its address (the endpoint) and an access key. Your downloadable product files are then stored there instead of on your web server.

S3-compatible storage requires **FluentCart Pro**. Without Pro, the **Add provider** button does not appear.

## Which Services Work

Any service that offers an S3-compatible API works. These are common choices:

* **DigitalOcean Spaces**
* **Wasabi**
* **Backblaze B2**
* **MinIO** (storage you run on your own server)
* **Linode (Akamai) Object Storage**
* **Scaleway Object Storage**
* **IDrive e2**
* **Hetzner Object Storage**
* **Cloudflare R2**. R2 also has its own [Cloudflare R2](/guide/storage/cloudflare-r2) integration, which can create buckets for you. Use either one.

For **Amazon S3** itself, use the dedicated [Amazon S3](/guide/storage/aws-s3) integration instead.

::: warning Not every storage service is S3-compatible
This feature does not work with Google Drive, Dropbox, OneDrive, Box, FTP or SFTP servers, or a normal folder on your web host. These services do not speak the S3 API. If you are not sure, search your provider's documentation for "S3-compatible API" or "S3 endpoint".
:::

## Before You Start

In your provider's dashboard, do two things:

1. **Create a bucket.** A bucket is the folder-like container that holds your files.
2. **Create an access key.** You get two values: an **access key** (a public ID) and a **secret key** (a private password). Most providers show the secret key only once, so copy it right away.

You also need the **endpoint** (the S3 API address) and, for most providers, the **region**. The table shows where to find them.

| Provider | Endpoint format | Region | Where to find it |
|---|---|---|---|
| DigitalOcean Spaces | `https://<region>.digitaloceanspaces.com` | The region slug, for example `nyc3` | The Space's **Origin Endpoint**, without the bucket name at the start |
| Wasabi | `https://s3.<region>.wasabisys.com` | For example `us-east-1` | Wasabi's list of service URLs for your bucket's region |
| Backblaze B2 | `https://s3.<region>.backblazeb2.com` | For example `us-west-004` | The **Endpoint** shown on your bucket in **Buckets** |
| MinIO | Your server's HTTPS address, for example `https://minio.example.com` | Usually `us-east-1` | Your MinIO server settings |
| Other providers | Shown in the provider's dashboard | Shown next to the endpoint | Look for "S3 endpoint" or "S3 API" on the bucket page |

Enter the endpoint without the bucket name and without any path. For example, use `https://nyc3.digitaloceanspaces.com`, not `https://my-bucket.nyc3.digitaloceanspaces.com/files`.

## Add the Provider

1. Go to **FluentCart** > **Settings** > **Storage Settings**.
2. Click **Add provider** at the top right of the **Storage Providers** screen.

![Screenshot of the Storage Providers screen with the Add provider button](/images/storage/s3-compatible/storage-providers-list.webp)

3. In the **Add S3-compatible provider** window, enter:
    * **Name:** a label for you, for example `DigitalOcean Spaces`. It shows in the storage list and the product file picker.
    * **Endpoint:** the S3 API address from the table above.
4. Click **Add provider**.

![Screenshot of the Add S3-compatible provider window](/images/storage/s3-compatible/add-provider.webp)

FluentCart opens the new provider's setup page. Setup has two steps: **Connection** and **Bucket**.

You can add more than one provider. Each one appears as its own row on the **Storage Providers** screen.

### Step 1: Connection

Fill in the connection details:

* **Name** and **Endpoint:** the values you entered when you added the provider. You can change them here.
* **Region:** the region of your bucket. Most providers show it next to the endpoint. Use `auto` if the provider does not name one.
* **Access Key** and **Secret Key:** the key pair from your provider's dashboard.

Click **Next**.

![Screenshot of the Connection step with Advanced settings open](/images/storage/s3-compatible/step-connection.webp)

### Step 2: Bucket

Under **Bucket name**, choose how to pick your bucket:

* **Enter bucket name:** type the name of a bucket that already exists.
* **Select from existing:** FluentCart loads the buckets your key can see. Use **Search buckets** to filter the list, then click a bucket. Click **Reload bucket list** if a new bucket is missing.

Some keys are limited to one bucket and cannot list buckets. If you see "This key cannot list buckets. Enter the bucket name instead.", choose **Enter bucket name** and type it.

![Screenshot of the Bucket step with Select from existing chosen](/images/storage/s3-compatible/step-bucket.webp)

Click **Save Settings**. FluentCart checks the connection before it saves. If the check fails, nothing is saved and a message tells you what to fix. See [Troubleshooting](#troubleshooting).

### Turn the Provider On

After a successful save, the provider shows a summary card with its **Endpoint**, **Bucket**, **Region** and **URL style**.

![Screenshot of the S3-compatible provider summary card](/images/storage/s3-compatible/connected.webp)

* **Switch:** turn the provider on or off. A new provider starts off, so turn it on to use it.
* **Check again:** test the saved connection again.
* **Edit Config:** reopen the two setup steps.
* **Delete:** remove the provider after you confirm.

When the provider is on, it appears in the product file picker.

## Advanced: Path-Style Requests

In the **Connection** step, click **Advanced settings** to see **Path-style requests**. It controls how FluentCart builds file addresses:

* **On** (default): `https://host/bucket/file`
* **Off:** `https://bucket.host/file`

Keep it on for MinIO, for endpoints that are an IP address, and for bucket names that contain dots. Turn it off only if your provider requires virtual-hosted style, for example Alibaba Cloud OSS.

## Use It for Product Files

1. Open a product and go to **Downloadable Asset(s)**.
2. Click **Add**, then **Choose File**.
3. In the **Storage Providers** window, click your provider's name on the left.
4. Use the **Upload** tab to upload a new file, or the **Select Files** tab to pick a file already in the bucket.
5. Click **Confirm**, then **Save Asset**.

![Screenshot of the product file picker showing the S3-compatible provider](/images/storage/s3-compatible/file-picker.webp)

When a customer downloads the file, FluentCart gives them a signed link that expires. By default, the link is valid for 7 days. For the full product setup, see [creating digital products](/guide/product-types-creation/creating-digital-products).

## Rules Worth Knowing

* **The endpoint must be a public `https://` address.** FluentCart refuses local, private and reserved addresses, such as `localhost` or `192.168.x.x`.
* **Keys are stored encrypted and never shown again.** The key fields show "Saved. Enter a new key to replace it." Leave them empty to keep the saved keys.
* **A new endpoint needs the keys again.** If you change the endpoint, enter both the access key and the secret key again.
* **A provider in use is locked.** While product files use the provider, you cannot change its bucket or endpoint, and you cannot delete it. The message tells you how many files use it, for example "Used by 3 files. Remove or move them before deleting this provider." Remove those files from your products, or move them to another provider, first.
* **An upload replaces a file with the same name.** Uploading a file whose name already exists in the bucket overwrites the old file.

## Troubleshooting

| Message | Cause | Fix |
|---|---|---|
| "The secret key does not match the access key." | The secret key is wrong or incomplete. | Copy the secret key again, with no extra spaces. If you lost it, create a new key pair. |
| "The provider does not know this access key." | The access key is wrong, deleted, or belongs to another provider or region. | Check the access key in your provider's dashboard. |
| "Bucket "…" does not exist at this endpoint." | The bucket name is wrong, or the bucket is at a different endpoint. | Check the spelling, or use **Select from existing**. Check that the endpoint matches the bucket's region. |
| "The bucket is in another region. Set Region to …" | The **Region** field does not match the bucket. | Enter the region the message names in **Region**. |
| "Could not reach the endpoint: …" | Your server cannot connect to the endpoint, or the connection timed out. | Check the endpoint address. Ask your host whether outgoing connections are blocked. |
| "The secure (TLS) connection to the endpoint failed: …" | The endpoint's HTTPS certificate is invalid or expired. | Use an endpoint with a valid certificate. For MinIO, install a trusted certificate on your server. |
| "The endpoint points to a private, loopback or reserved address. Use a public host." | The endpoint is a local or private address. | Use a public HTTPS address that the internet can reach. |
| "This key cannot list buckets. Enter the bucket name instead." | The key is limited to one bucket. | Choose **Enter bucket name** and type the bucket name. |
| "Enter the access key and secret key again to use a new endpoint." | You changed the endpoint but left the key fields empty. | Enter both keys again, then save. |
| "Requests to storage providers cannot go through the site's HTTP proxy, because the endpoint address cannot be checked." | Your site sends outgoing requests through a proxy. | Ask your host or developer to let your site reach the endpoint directly, without the proxy. |
