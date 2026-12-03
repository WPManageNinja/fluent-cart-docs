# Tigris

[Tigris](https://www.tigrisdata.com/) is a globally distributed object storage service that speaks the S3 API. Tigris does not charge for data transfer out, so you do not pay each time a customer downloads a file. That makes it a good fit for stores that sell large digital files to customers around the world.

FluentCart connects to Tigris as an [S3-compatible provider](/guide/storage/s3-compatible). You add it once under **Storage Settings**, and it then appears as its own tab whenever you attach a file to a digital product.

::: info
S3-compatible providers, including Tigris, require **FluentCart Pro**.
:::

## Before You Start

You need:

* A **Tigris account**.
* A **bucket** in Tigris to hold your product files.
* A Tigris **access key** with read and write access to that bucket. It gives you an **Access Key ID** and a **Secret Access Key**.

Tigris's S3 endpoint is `https://t3.storage.dev` and its region is `auto`. You enter both in FluentCart.

## Step 1: Create a Bucket in Tigris

1. Go to [storage.new](https://storage.new/) and sign in to the Tigris dashboard.
2. Enter a unique **bucket name**. You cannot change it later.
3. Choose the bucket location and the default storage tier. The default location (Global) and the **Standard** tier suit most stores.
4. Click **Create Bucket**.

Tigris buckets are private by default. Keep yours private: FluentCart gives each customer a signed download link, so the files never need to be public.

## Step 2: Create an Access Key

1. Open the [Tigris console](https://console.storage.dev) and click **Access Keys** in the sidebar.
2. Click **Create New Access Key +**.
3. Enter a **Key Name**, for example `fluentcart-store`.
4. Under **Permissions**, give the key **Editor** or **ReadWrite** access to your bucket. FluentCart uploads and deletes files, so **ReadOnly** is not enough.
5. Click **Create**.
6. Copy the **Access Key ID** (it starts with `tid_`) and the **Secret Access Key** (it starts with `tsec_`). Tigris shows the secret only once, so store it somewhere safe.

See Tigris's [access key guide](https://www.tigrisdata.com/docs/iam/manage-access-key/) for more detail on permissions.

## Step 3: Add Tigris as a Storage Provider

1. In your WordPress dashboard, go to **FluentCart Pro > Settings > Storage Settings**.
2. On the **Storage Providers** screen, click **Add provider**.

![Screenshot of the Storage Providers screen with the Add provider button](/images/storage/tigris/tigris-storage-providers-list.webp)

3. In the **Add S3-compatible provider** dialog, fill in:
    * **Name:** `Tigris`. Only you see this name, in the storage list and the product file picker.
    * **Endpoint:** `https://t3.storage.dev`. Enter the address only, with no bucket name or path.
4. Click **Add provider**.

![Screenshot of the Add S3-compatible provider dialog filled in for Tigris](/images/storage/tigris/tigris-add-provider-dialog.webp)

FluentCart opens the Tigris setup, which has two steps: **Connection** and **Bucket**.

## Step 4: Connect Your Keys

On the **Connection** step:

* **Name** and **Endpoint** are filled in from the previous step.
* **Region:** enter `auto`.
* **Access Key:** paste the Access Key ID from Tigris.
* **Secret Key:** paste the Secret Access Key from Tigris.

Spaces pasted at the start or end of a key are removed automatically.

Under **Advanced settings**, leave **Path-style requests** switched on. It is on by default and works with Tigris.

Click **Next**.

![Screenshot of the Tigris Connection step with the Name, Endpoint, Region, Access Key and Secret Key fields](/images/storage/tigris/tigris-connection-step.webp)

## Step 5: Choose the Bucket

On the **Bucket** step, under **Connect an existing bucket**, pick how you give the bucket name:

* **Enter bucket name:** type the name of the bucket you created in Step 1.
* **Select from existing:** FluentCart lists the buckets your key can see. Click your bucket to select it, or use **Search buckets** and **Reload bucket list** if it is not there.

Click **Save Settings**. FluentCart checks the connection while it saves. When everything is correct, you see a message such as **Connected. Bucket "your-bucket" is reachable with these keys.**

![Screenshot of the Tigris Bucket step with a bucket selected from the existing list](/images/storage/tigris/tigris-bucket-step.webp)

## Step 6: Enable Tigris

Back on the Tigris page, switch on the toggle at the top right to enable the provider. The badge changes from **Inactive** to **Active**. You can only enable it once the access key, secret key and bucket are saved.

The page shows the saved **Endpoint**, **Bucket**, **Region** and **URL style**, plus three buttons:

* **Check again:** tests the connection with the saved settings.
* **Edit Config:** reopens the two setup steps.
* **Delete:** removes the provider from FluentCart. Your files stay in Tigris.

![Screenshot of the connected Tigris provider with its endpoint, bucket, region and URL style](/images/storage/tigris/tigris-connected.webp)

## Using Tigris for Product Files

When you add a downloadable asset to a [digital product](/guide/product-types-creation/creating-digital-products), click **Choose File**. The **Storage Providers** dialog lists **Tigris** next to **Local** and your other active providers. Select **Tigris** to:

* **Select Files:** pick a file already in your bucket. Search by name and press Enter to filter the list.
* **Upload:** upload a new file straight to your Tigris bucket.

![Screenshot of the Storage Providers dialog with Tigris selected, listing files from the bucket](/images/storage/tigris/tigris-product-file-picker.webp)

When a customer downloads the file, FluentCart gives them a signed link that expires after 7 days, the longest the S3 API allows. The file is downloaded under the name you gave it in FluentCart.

## Editing or Removing Tigris

* To change the keys, region or bucket, click **Edit Config**. Leave a key field empty to keep the saved key.
* If you change the **Endpoint**, enter the access key and secret key again.
* You cannot delete the provider while product downloads still use files stored in it. FluentCart shows **Used by 3 files. Remove or move them before deleting this provider.** (with your actual count). Remove those files from your products first.

## Troubleshooting

**"The secret key does not match the access key."**
The Secret Access Key belongs to a different key, or was not copied in full. Copy both values again from the same Tigris access key. If you lost the secret, create a new access key in Tigris.

**"Enter the endpoint as https://host, with no path."**
Enter exactly `https://t3.storage.dev`, with no bucket name, slash or path after it.

**"Select from existing" shows no buckets.**
The access key cannot list buckets, or the bucket belongs to another Tigris organization. Switch to **Enter bucket name** and type the bucket name instead, or check the key's permissions in Tigris.

**Uploads fail but the connection check passes.**
The key is probably **ReadOnly**. Give it **Editor** or **ReadWrite** access to the bucket in Tigris.

**I cannot switch the provider on.**
FluentCart needs the access key, secret key and bucket before it can enable a provider. Finish both setup steps and save first.
