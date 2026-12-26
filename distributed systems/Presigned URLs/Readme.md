# Presigned URLs

<sub>[Back to Distributed Systems](../Readme.md#content)</sub>

A **presigned URL** lets someone upload or download a file for a limited time without needing their own cloud credentials. Your application checks the user’s permission and signs a link. The signature lets the service verify what your application approved. The file travels directly between that service and the client.

**Amazon S3 checks a signed request. Amazon CloudFront checks a signed access policy before serving a file, even from cache.** Follow a course video from upload to playback to see which link to issue, when it expires and why a request might fail.

1. [Choosing who serves the file](#1-choosing-who-serves-the-file)
2. [What the S3 signature covers](#2-what-the-s3-signature-covers)
3. [A direct upload that prevents overwrites](#3-a-direct-upload-that-prevents-overwrites)
4. [How CloudFront protects cached files](#4-how-cloudfront-protects-cached-files)
5. [Link expiration and cache freshness](#5-link-expiration-and-cache-freshness)
6. [Reuse and revocation](#6-reuse-and-revocation)
7. [Diagnosing failed requests](#7-diagnosing-failed-requests)

## 1. Choosing who serves the file

Maya paid for course 42. When she presses Play, the course backend checks her enrollment and looks up the file for that lesson. Why look it up? If the backend signs any file path Maya supplies, she could request a video from course 43.

Amazon Simple Storage Service (**S3**) stores files as **objects** in a **bucket**. The object’s **key** is its name within the bucket, such as `courses/42/intro.mp4`. Amazon CloudFront is a **content delivery network (CDN)**. Its servers, called **edge locations**, can keep copies near viewers. The service that supplies the original file is the **origin**, here a private S3 bucket.

| What the course site needs | What the backend can issue | Where the bytes go |
|---|---|---|
| An instructor uploads a recording | S3 presigned `PUT` | Instructor → S3 |
| Maya downloads her personal certificate | S3 presigned `GET` | S3 → Maya |
| Many students watch the same video | CloudFront signed URL | CloudFront → viewers, with a shared cached copy when available |

Here `GET` reads a file and `PUT` writes one. Both are methods of the Hypertext Transfer Protocol (HTTP). This site sends uploads straight to S3. CloudFront can also forward `PUT` if the distribution and origin allow it.

## 2. What the S3 signature covers

Read the arrows from top to bottom. For a direct download, Maya’s browser makes two requests. The backend returns the signed link. S3 returns the video.

![s3-presigned-url-sequence.svg](images/s3-presigned-url-sequence.svg)

The backend uses a **role**, an identity in Amazon Web Services (AWS). AWS Identity and Access Management (IAM) controls what the role can do. With the role’s credentials, the backend’s software development kit (**SDK**) signs the URL locally.

**S3 checks permissions when the client uses the link.** A backend with only `s3:GetObject` can generate an upload URL. S3 will verify the signature but deny the write because the role lacks `s3:PutObject`.

### Reading the link

Suppose the backend signs at noon on July 1, 2026, in Coordinated Universal Time (UTC). Both URL examples use placeholders and line breaks.

```text
https://course-files.s3.us-east-1.amazonaws.com/courses/42/intro.mp4
?X-Amz-Algorithm=AWS4-HMAC-SHA256
&X-Amz-Credential=<key-id-and-encoded-scope>
&X-Amz-Date=20260701T120000Z
&X-Amz-Expires=300
&X-Amz-SignedHeaders=host
&X-Amz-Security-Token=<session-token>
&X-Amz-Signature=<signature>
```

- `X-Amz-Expires=300` requests **five minutes from signing**. If Maya clicks at 12:04, she has one minute left to start a request.
- `X-Amz-Credential` identifies the access key and its scope (date, region and service). Temporary credentials also require the session token. The secret access key stays with the signer.
- AWS Signature Version 4 (**SigV4**) covers the method, path, query parameters except the signature itself, and the headers named in `X-Amz-SignedHeaders`. Only `host` is listed here. Changing `GET` to `PUT` breaks the signature even though the method never appears in the URL.

## 3. A direct upload that prevents overwrites

Suppose the instructor uploads a recording and loses the connection before seeing a response. Will retrying overwrite a successful upload?

An ordinary presigned `PUT` can replace the object at its key. Random keys keep separate uploads apart, but retries use the **same key**. Signing the `If-None-Match: *` header makes S3 accept the write only if there is no current object at that key.

### The backend chooses the destination

After checking that the instructor can edit course 42, the backend creates a five-minute URL with Boto3, the AWS SDK for Python. This example assumes a bucket named `course-files` in `us-east-1` and role credentials with write access to `incoming/42/`.

```python
from uuid import uuid4

import boto3
from botocore.config import Config

s3 = boto3.client("s3", region_name="us-east-1",
                  config=Config(signature_version="s3v4"))
key = f"incoming/42/{uuid4()}.mp4"
url = s3.generate_presigned_url(
    "put_object",
    Params={"Bucket": "course-files", "Key": key,
            "ContentType": "video/mp4", "IfNoneMatch": "*"},
    ExpiresIn=300,
)
```

### The client sends the file

The backend saves `key` and returns `url` with the required header values. Here `X-Amz-SignedHeaders` lists `content-type`, `host` and `if-none-match`. Given the URL in `UPLOAD_URL`, `curl` supplies the host automatically and `--upload-file` selects `PUT`.

```bash
curl --fail-with-body --upload-file intro.mp4 \
  --header 'Content-Type: video/mp4' \
  --header 'If-None-Match: *' \
  "$UPLOAD_URL"
```

If the first write succeeds, a repeat while the object exists returns **`412 Precondition Failed`**. The backend can check the stored object before asking the instructor to try again. If the object is deleted while the URL is still valid, the condition can pass again.

**A successful write does not prove the file is a video.** With `UNSIGNED-PAYLOAD`, the signature covers the declared type but leaves the bytes unspecified. A text file labeled `video/mp4` could pass. S3 can verify a checksum to detect transfer errors. Inspect the recording before publishing it under `courses/42/`.

For a large recording, **multipart upload** lets the client retry only a failed part. The backend can initiate the upload, presign each `UploadPart` with its upload ID and part number, then complete the upload after all parts arrive. A regular `PutObject` URL cannot authorize these separate operations.

## 4. How CloudFront protects cached files

When Maya plays the published video, her browser is the **viewer**. A CloudFront **distribution** connects a domain such as `media.example.com` to an origin. Its **cache behaviors** are rules selected by path. CloudFront applies the first matching rule. For `courses/*`, require signed URLs or signed cookies and trust a **key group** containing the backend’s public key.

The backend signs the access policy with the matching private key. This key pair is separate from the role credentials used for S3. Follow the two branches after CloudFront verifies the policy. Only the lower branch needs a request to S3, which CloudFront signs using **Origin Access Control (OAC)**.

![cloudfront-signed-url-sequence.svg](images/cloudfront-signed-url-sequence.svg)

### What the viewer presents

A **canned policy** covers one resource URL until a deadline. Here `Expires` expresses the same 12:05 UTC deadline on July 1, 2026 as an absolute Unix timestamp in seconds.

```text
https://media.example.com/courses/42/intro.mp4
?Expires=1782907500
&Signature=<policy-signature>
&Key-Pair-Id=<public-key-id>
&Hash-Algorithm=SHA256
```

CloudFront reconstructs the policy from the resource and deadline. `Key-Pair-Id` identifies the public key used to verify the signature. Swapping the hostname in an S3 link cannot produce this policy signature. It also changes the host that SigV4 covered.

A **custom policy** travels in the `Policy` parameter in place of `Expires`. It can add a start time, a wildcard path or a source address restriction. The `IpAddress` condition supports IPv4 only. Leave IPv6 disabled on that distribution when using it.

For a player that fetches hundreds of video segments, **signed cookies** can carry one policy covering the lesson’s files. A player that sends the cookies can use ordinary segment URLs. CloudFront checks each segment request.

### Who may read the private bucket

Follow the red arrow for an expired link and the green arrow for an authorized cache hit. Neither path reaches S3.

![cloudfront-authorization-and-cache.svg](images/cloudfront-authorization-and-cache.svg)

- **Viewer access.** CloudFront checks the link’s signature and policy before looking up the file. Finding a fresh matching copy is a **cache hit**. S3 receives no request on that path.
- **Origin access.** A **cache miss** may require a fetch from S3. Here OAC always signs that request with SigV4. A bucket policy grants the CloudFront service `s3:GetObject` only for this distribution. The viewer needs only the CloudFront link.

OAC alone leaves the viewer rules unchanged. A publicly readable bucket would also let viewers bypass CloudFront entirely by going directly to S3.

## 5. Link expiration and cache freshness

**Link expiration** determines whether a new request can start. A cached response’s **time to live (TTL)** determines how long CloudFront can treat it as fresh. Suppose Maya’s URL expires at 12:05 and the video stays fresh at this edge until 13:00. Compare the old link at 12:06 with a renewed link at 12:07.

![url-expiration-versus-cache.svg](images/url-expiration-versus-cache.svg)

A **cache key** identifies which response to serve. Links with different signatures can share a cache key, so a renewed link can reuse the same video. If an origin varies the content by a query parameter such as `lang`, include it in the cache key so viewers get the right language.

CloudFront’s cache settings and response headers such as `Cache-Control` govern freshness. A copy can be evicted early.

### What if playback is already underway?

S3 and CloudFront check expiration when each request arrives. A download started at 12:04 can finish after 12:05. Seeking to a later point may trigger a new `Range` request for part of the video. At 12:06 that request needs a new link. Expiration cannot erase bytes already downloaded.

### How long can S3 honor the link?

SigV4 allows up to seven days through an SDK, but temporary credentials can expire sooner. If a one-hour link uses a role session with 20 minutes left, it has at most 20 minutes. A bucket policy can shorten that window further by limiting `s3:signatureAge`. CloudFront viewer policies have their own deadlines even when S3 stores the video.

## 6. Reuse and revocation

Treat a signed link as a **bearer token**. Anyone with a copy can reuse it while the request meets its conditions. Use HTTPS and redact the query string from logs. For auditing, record who requested the link, the object, operation and deadline.

Logging out or canceling a subscription leaves Maya’s existing link intact. Keep lifetimes short and recheck enrollment before renewing.

A one-time invitation can still reveal a reusable URL. To enforce a single download, the service authorizing it must check and mark the grant as used in one operation. Decide how to handle retries and range requests.

| To stop access early | What else is affected |
|---|---|
| Revoke the S3 signing credentials or remove the required permission | Other requests relying on those credentials or permissions |
| Remove the old public key from CloudFront’s trusted keys for the path | All links and cookies relying on that key once the change takes effect |

Signing new links with a different key leaves old ones usable while the old key remains trusted. Removing S3 origin access alone can block a fetch but still leave cached copies available to authorized viewers.

## 7. Diagnosing failed requests

An HTTP `403 Forbidden` from CloudFront can come from the viewer check or the origin. Check which service denied the request before changing permissions.

| Symptom | What to check |
|---|---|
| S3 `SignatureDoesNotMatch` | Compare method, host, path, query and signed headers. Check the signer’s clock and whether a proxy changed the request. |
| S3 `ExpiredToken` | Refresh the signing credentials and issue a new URL. |
| S3 `AccessDenied` | Check the role’s permissions on that key and any explicit denial in a policy. |
| CloudFront rejects the viewer | Check the first matching behavior, trusted key, policy conditions and URL. Include content query parameters **before** signing. |
| CloudFront gets a denial from S3 | Check the object path, OAC and the bucket policy for this distribution. |

If `curl` works but a browser upload fails, inspect the **preflight** request the browser sends before `PUT`. The bucket’s **Cross-Origin Resource Sharing (CORS)** rules must allow the website’s origin, the method and the requested headers. S3 still checks authorization separately.

## Check your understanding

1. Why should the backend look up the file for a lesson instead of signing a path Maya sends?

   <details>
   <summary>Answer</summary>

   It can verify her enrollment for that lesson and limit the link to the corresponding object.

   </details>

2. A read-only role signs a `PUT`. When does it fail?

   <details>
   <summary>Answer</summary>

   Signing can succeed locally. S3 checks write permission when the upload arrives.

   </details>

3. The first upload timed out and the retry returns `412`. What might have happened?

   <details>
   <summary>Answer</summary>

   S3 may have stored the first upload. The signed `If-None-Match: *` prevents replacing it. Check the object.

   </details>

4. Why can a private bucket still serve a video to everyone through CloudFront?

   <details>
   <summary>Answer</summary>

   OAC authenticates CloudFront to S3. The matching behavior must also restrict viewers.

   </details>

5. Maya starts downloading at 12:04. Her link expires at 12:05. Why might seeking at 12:06 fail even if the video is cached?

   <details>
   <summary>Answer</summary>

   The existing transfer can continue. A new range request must pass the time check before CloudFront looks in the cache.

   </details>

6. Maya cancels. Why might a friend still be able to use her link?

   <details>
   <summary>Answer</summary>

   CloudFront checks the signed policy without consulting the enrollment database. The link can still be valid.

   </details>

7. An upload works from the terminal but the browser blocks it before sending `PUT`. Where would you look first?

   <details>
   <summary>Answer</summary>

   Check the CORS preflight against the allowed website origin, method and headers.

   </details>

# Sources

- [AWS — How presigned requests delegate access](https://docs.aws.amazon.com/prescriptive-guidance/latest/presigned-url-best-practices/overview.html)
- [Amazon S3 — Buckets and object keys](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [Amazon S3 — Presigned URLs, permissions, expiration, auditing and errors](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html)
- [Amazon S3 — SigV4 query parameters and signed headers](https://docs.aws.amazon.com/AmazonS3/latest/developerguide/sigv4-query-string-auth.html)
- [AWS SDK for Python — Generating a presigned URL with SigV4](https://docs.aws.amazon.com/boto3/latest/reference/services/s3/client/generate_presigned_url.html)
- [AWS SDK for Python — PutObject parameters](https://docs.aws.amazon.com/boto3/latest/reference/services/s3/client/put_object.html)
- [curl — Sending a file with PUT](https://curl.se/docs/manpage.html)
- [Amazon S3 — Preventing overwrites with conditional writes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/conditional-writes.html)
- [AWS — Choosing upload keys and limiting permissions](https://aws.amazon.com/blogs/compute/securing-amazon-s3-presigned-urls-for-serverless-applications/)
- [OWASP — File type and content validation](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)
- [Amazon S3 — Multipart uploads](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html)
- [Amazon CloudFront — Edge locations, distributions and origins](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html)
- [Amazon CloudFront — HTTP methods for S3 origins](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/RequestAndResponseBehaviorS3Origin.html)
- [Amazon CloudFront — Cache behavior precedence](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistValuesCacheBehavior.html)
- [Amazon CloudFront — Signed URL checks and request expiration](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-signed-urls.html)
- [Amazon CloudFront — Canned policies](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-creating-signed-url-canned-policy.html)
- [Amazon CloudFront — Custom policies](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-creating-signed-url-custom-policy.html)
- [Amazon CloudFront — Signed cookies](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-signed-cookies.html)
- [Amazon CloudFront — Protecting private S3 origins with OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
- [Amazon CloudFront — Cache keys](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/understanding-the-cache-key.html)
- [Amazon CloudFront — Query parameters and cache variants](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/QueryStringParameters.html)
- [Amazon CloudFront — Cache expiration and eviction](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Expiration.html)
- [AWS — Reuse and revocation of presigned requests](https://docs.aws.amazon.com/prescriptive-guidance/latest/presigned-url-best-practices/faq.html)
- [AWS — Protecting signatures in logs](https://docs.aws.amazon.com/prescriptive-guidance/latest/presigned-url-best-practices/logging-interactions.html)
- [Amazon CloudFront — Trusted keys and key rotation](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-trusted-signers.html)
- [Amazon CloudFront — HTTP 403 errors](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/http-403-permission-denied.html)
- [Amazon S3 — Browser preflight requests and CORS](https://docs.aws.amazon.com/AmazonS3/latest/userguide/cors.html)
