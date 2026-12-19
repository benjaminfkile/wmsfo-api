# WMSFO v2 platform

Everything outside the codebases: environments, storage and CDN, database, gateway manifest and container secret, identity, email, IAM, DNS, hosting, CI/CD, observability, runbooks, the legacy migration tool, and the cut-over. The design overview (`DESIGN.md`) is authoritative; the shared contracts (`docs/contracts.md`) fix every name and shape used here. Choices this document makes are listed in section 16; choices that need the owner are in section 17.

---

## 0. Placeholders and environments

### 0.1 Placeholders

Every environment-specific value is a placeholder with a dev value and a prod value. The contracts' placeholders apply unchanged; this document adds the ones below.

| Placeholder | Meaning |
|---|---|
| `<secret-name>` | Secrets Manager secret holding the API container env. One per environment. |
| `<oidc-role-arn>` | IAM role GitHub Actions assumes through OIDC to push images. |
| `<alarm-topic>` | SNS topic that CloudWatch alarms publish to (prod). |
| `<ses-events-topic>` | SNS topic that receives SES bounce, complaint, and reject events. |
| `<inbox-address>` | The team mailbox: contact-form notifications, SES event mail, alarm mail. |
| `<oncall-number>` | Phone number subscribed to `<alarm-topic>` by SMS on event night. |
| `<db-master-user>` | The RDS master user. Creates databases and roles; never used by the API or the migration tool. |
| `<legacy-db-name>` | The legacy database for the environment being migrated (source, read only). |
| `<legacy-db-user>` | A login that can read `<legacy-db-name>`. |
| `<docker-bridge-ip>` | Address of the instance's Docker bridge, where the gateway's internal listener answers on port 8080. |
| `<cognito-prefix>` | The hosted UI domain prefix; `<cognito-domain>` is `<cognito-prefix>.auth.<region>.amazoncognito.com`. |
| `<asg-name>` | The gateway fleet's Auto Scaling group. |
| `<distribution-arn>` | The CloudFront distribution's ARN, used by the bucket policy's origin access control condition. |
| `<basemap-build-url>` | A published OpenStreetMap basemap build in PMTiles form: the source of the seeded valley extract and of the glyph set (1.8). The tile CLI probes the newest daily build itself. |
| `<elevation-tiles-url>` | The tile URL template of a public terrarium-encoded elevation tile set, the tile CLI's terrain source (1.8). |
| `<allowlist-secret>` | Secrets Manager secret holding the dev allow list, a JSON array of addresses and patterns (sections 4.1, 5, 6.2b). |
| `<instance-role>` | The gateway fleet's instance role, which carries the inline policy `wmsfo-api` (6.1). |
| `<signup-gate-function>` | The environment's sign-up gate Lambda: dev `wmsfo-dev-gate` (its name from before the prod function existed), prod `wmsfo-signup-gate-prod` (6.2b). |
| `<signup-block-secret>` | Secrets Manager secret holding the environment's block list, a JSON array of patterns the API writes and the sign-up gate reads (3.2, 6.1, 6.2b). One per environment; where the two appear side by side (6.1) the prod one is `<signup-block-secret-prod>`. |

### 0.2 What differs between dev and prod

| Item | dev | prod |
|---|---|---|
| Manifest service, hub channel prefix, `WMSFO_SERVICE_NAME` | `wmsfo-api-dev` | `wmsfo-api` |
| Beacon services on the fleet (section 3.6) | `simulator-beacon-dev` | none; the simulator is never registered in prod, and the legacy beacon runs off the fleet (section 3.6) |
| Simulator control page | `<simulator-domain>` (Vercel, from `main`): the only one, driving the dev simulator | none |
| Git branch that deploys it | `dev` | `main` |
| GitHub Actions environment | `dev` | `prod` |
| Image tag | `<sha>-dev` | `<sha>-prod` |
| Database, roles | `wmsfo_dev`; `wmsfo_app_dev`, `wmsfo_migrate_dev` | `wmsfo_prod`; `wmsfo_app_prod`, `wmsfo_migrate_prod` |
| Container secret | `<secret-name>` (dev) | `<secret-name>` (prod) |
| Sign-up gate (6.2b) | `wmsfo-dev-gate`: the block list, the invitation list, and the SES sync | `wmsfo-signup-gate-prod`: the block list only |
| Bucket, distribution | dev `<bucket>`, dev `<cdn-domain>` | prod `<bucket>`, prod `<cdn-domain>` |
| Cognito pools, managed login domains, clients | people pool `wmsfo-dev` and admin pool `wmsfo-admin-dev`, their dev domains, dev client ids | people pool `wmsfo-prod` and admin pool `wmsfo-admin-prod`, their prod domains, prod client ids |
| Public site | `<preview-site-domain>` (Vercel preview from `dev`) | `<site-domain>` (Vercel production from `main`) |
| Admin panel | `<admin-dev-domain>` (Vercel, from `dev`) and `http://localhost:5174` | `<admin-domain>` (Vercel production from `main`) |
| `WMSFO_SITE_BASE_URL` | `https://<preview-site-domain>` | `https://<site-domain>` |
| `WMSFO_CORS_ORIGINS` | `https://<preview-site-domain>,https://<admin-dev-domain>,http://localhost:5173,http://localhost:5174` | `https://<site-domain>,https://<admin-domain>` |
| `realtimeAllowedOrigins` | `https://<preview-site-domain>,http://localhost:5173` | `https://<site-domain>` |
| SES configuration set | `wmsfo-dev` | `wmsfo-prod` |
| CloudWatch log group | `/gateway/services/wmsfo-api-dev` | `/gateway/services/wmsfo-api` |
| Metric namespace | `WMSFO/dev` | `WMSFO/prod` |
| Alarms | full alarm set (section 10.3), names under the dev prefix `wmsfo-dev-` | full alarm set (section 10.3) |
| Fleet | shared, two small instances day to day | same fleet, scaled to 10 or more large instances before the event |

Shared by both environments: the AWS account, `<region>`, the gateway fleet and `<gateway-domain>`, the ALB, the RDS instance, the ECR repository `wmsfo-api`, the SES domain identity `<mail-domain>`, the GitHub repositories, `<inbox-address>`.

`<api-domain>` is one per environment: the ALB host rule for the prod host rewrites to `/wmsfo-api`, the one for the dev host rewrites to `/wmsfo-api-dev` (section 7).

---

## 1. Storage: S3 and CloudFront

### 1.1 Bucket settings

One bucket per environment. Settings, identical in both:

| Setting | Value |
|---|---|
| Object Ownership | Bucket owner enforced (ACLs disabled). |
| Block Public Access | All four settings true. The bucket is private; CloudFront reads it through origin access control (1.3, 1.6). |
| Versioning | Off. Every key except `live/location.json` and the `contact-inbox/` keys is content-hashed and immutable; a `contact-inbox/` key is unique per submission and written once; `live/location.json` is rewritten about once a second while live. |
| Default encryption | SSE-S3 (`AES256`). |
| Lifecycle rules | Four. Two are filtered by object tag and expire current versions: `wmsfo-media-pending` (tag `state=pending`, expire after 1 day) and `wmsfo-media-orphaned` (tag `state=orphaned`, expire after 7 days). The third, `wmsfo-abort-multipart`, is not filtered (every key) and only aborts incomplete multipart uploads after 1 day (`AbortIncompleteMultipartUpload`, `DaysAfterInitiation` 1): the map package uploads the tile CLI starts through the API (1.8) and abandons. The fourth, `wmsfo-contact-inbox`, is filtered by the prefix `contact-inbox/` and expires current versions after 7 days: the contact form objects the leader's import chore (contracts 7.6) did not reach because it was down; the chore deletes every object it imports, so in normal running nothing lives long enough to expire. The rules are created with the bucket, outside this repository. Nothing else untagged ever expires: the current snapshot may be months old, and every other object is deleted explicitly by the API (`DELETE /admin/routes/{id}`, `DELETE /admin/media/{id}`, `DELETE /admin/maps/{id}`, the theme and sprite deletes). |
| Request metrics | One filter, id `live`, prefix `live/`, so `AllRequests`, `PutRequests`, `GetRequests`, `4xxErrors`, `5xxErrors` exist for the live object (section 10). |
| Server access logging, event notifications, Object Lock, Transfer Acceleration, static website hosting | Off. |
| CORS | One rule for the admin panel's presigned `PUT` uploads (1.4). Reads never hit the bucket directly; the distribution answers CORS for them (section 1.6.2). |
| Policy | Section 1.3. |

### 1.2 Key layout, headers, and content types

Every object is written with exactly these `PutObject` parameters. `{sha256}` is the lowercase hex SHA-256 of the object bytes (contracts 1.6).

| Key | `Content-Type` | `Cache-Control` | Written by | Overwritten |
|---|---|---|---|---|
| `live/location.json` | `application/json; charset=utf-8` | `s-maxage=1, max-age=0` | API node (contracts 1.8) | Yes, in place, on every trigger |
| `snapshots/{sha256}.json` | `application/json; charset=utf-8` | `public, max-age=31536000, immutable` | API node, inside the admin transaction | Never (same content, same key) |
| `routes/{sha256}.json` | `application/json; charset=utf-8` | `public, max-age=31536000, immutable` | API node on `POST /admin/routes`; the migration tool | Never |
| `media/{mediaId}/{filename}` | the declared type: `image/png`, `image/jpeg`, `image/webp`, `image/gif`, `image/svg+xml` (verified against the bytes at confirm) | `public, max-age=31536000, immutable` | The admin panel through a presigned `PUT` that the API signs (1.5); the migration tool | Never; tagged `state=pending` until the API confirms, `state=orphaned` when unreferenced for 30 days |
| `media/{mediaId}/w{width}.webp` | `image/webp` | `public, max-age=31536000, immutable` | API node at confirm (widths 480, 960, 1600 below the source width) | Never; tagged with its original |
| `icons/{sha256}.svg` | `image/svg+xml` | `public, max-age=31536000, immutable` | The node that migrates on boot, once per icon library change | Never |
| `email/{sha256}.png` | `image/png` | `public, max-age=31536000, immutable` | The node that migrates on boot, once per email logo change (`templates/email/logo.png`; written when the key is absent) | Never |
| `maps/{packageKey}/tiles.pmtiles`, `maps/{packageKey}/terrain.pmtiles` | `application/octet-stream` | `public, max-age=31536000, immutable` | The tile CLI from an operator's machine (1.8), through the multipart upload the API starts and signs part by part (contracts 4.5 Maps); the headers are fixed when the API starts the upload | Never; a package with another box or zoom range has another key |
| `maps/{packageKey}/manifest.json` | `application/json; charset=utf-8` | `public, max-age=31536000, immutable` | API node at the map confirm | Never |
| `themes/{sha256}.json` | `application/json; charset=utf-8` | `public, max-age=31536000, immutable` | API node on a theme create or style replace; the node that migrates on boot for the seeded themes (written when the key is absent) | Never (same content, same key) |
| `contact-inbox/{receivedAt as yyyyMMddTHHmmssfffZ}-{16 random hex}.json` | `application/json` | `private, no-store` | API node on `POST /contact` (contracts 4.3), one attempt with a 3 s timeout, no tag | Never; the key is unique per submission. The leader's import chore reads and deletes it (contracts 7.6); the `wmsfo-contact-inbox` rule (1.1) expires what it leaves |
| `themes/{themeId}/sprites/{sha256}/sprite.json`, `sprite.png`, `sprite@2x.json`, `sprite@2x.png` | `application/json; charset=utf-8`, `image/png` | `public, max-age=31536000, immutable` | The admin panel through a presigned `PUT` that the API signs, as for media (1.5); `{sha256}` is the hash of the canonical `sprite.json`, so a re-upload is a new prefix | Never; tagged `state=pending` until the API's sprite confirm; the previous prefix stays |

No prefix other than `live/`, `snapshots/`, `routes/`, `media/`, `icons/`, `email/`, `maps/`, `themes/`, and `contact-inbox/` is written by the API, and `maps/` is written from outside the fleet only through the upload URLs the API signs; the operator uploads `basemap/` by hand (1.8) and nothing else writes, tags, or deletes under it. Every object is private to the bucket and public through the distribution; a `contact-inbox/` object carries `private, no-store` so no cache keeps it, lives at most until the next import run, and sits at a key with 64 random bits that no client is ever told. No `ACL` parameter is sent (ACLs are disabled). No `Expires` header. No object metadata beyond the two headers above; the only tags ever set are `state=pending` (by the presigned upload and the variant PUTs) and `state=orphaned` (by the orphan chore), and confirm removes the pending tag.

`PutObject` call shape the API uses for every JSON object:

```csharp
new PutObjectRequest
{
    BucketName = cfg.Bucket,                       // WMSFO_S3_BUCKET
    Key = key,
    InputStream = new MemoryStream(bytes),         // canonical bytes, contracts 1.6
    ContentType = "application/json; charset=utf-8",
    Headers = { CacheControl = cacheControl },      // one of the two values above
}
```

The live-object PUT uses a 3 s total timeout on the ingest path (the beacon's response never waits on it) and one attempt; the admin path retries three times one second apart (contracts 1.8). The snapshot and route PUTs inside an admin transaction, the variant PUTs at media confirm, the icon PUTs at boot, and the contact inbox PUT on `POST /contact` use one attempt with a 3 s timeout each (contracts 7.3 and 4.3, api.md 11.3 and 11a.7). A presigned upload URL is valid 15 minutes and fixes the key, the content type, and the pending tag. A presigned `UploadPart` URL for a map archive is valid 15 minutes and fixes the key, the upload id, and the part number; the content type and the cache header were fixed when the API started the upload. The manifest and style PUTs use one attempt with a 3 s timeout like the other JSON objects.

### 1.3 Bucket policy

Read for the distribution only, through origin access control. Writes come only through IAM (the instance role, which also signs the browser's upload URLs, and operator identities), so the policy has no write statements.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "CloudFrontRead",
      "Effect": "Allow",
      "Principal": { "Service": "cloudfront.amazonaws.com" },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::<bucket>/*",
      "Condition": { "StringEquals": { "AWS:SourceArn": "<distribution-arn>" } }
    }
  ]
}
```

A direct request to the S3 endpoint answers `403`. Listing the bucket through the distribution answers `403` too (no `s3:ListBucket`), which CloudFront caches for 1 s (section 1.6).

### 1.4 Bucket CORS

One rule, for the admin panel's presigned uploads, which go to the bucket's S3 endpoint and not through the distribution:

```json
[
  {
    "AllowedOrigins": ["https://<admin-domain>"],
    "AllowedMethods": ["PUT"],
    "AllowedHeaders": ["Content-Type", "x-amz-tagging"],
    "ExposeHeaders": ["ETag"],
    "MaxAgeSeconds": 3600
  }
]
```

The dev bucket lists `https://<admin-dev-domain>` and `http://localhost:5174` instead. The rule is unchanged by the tracker maps and themes: a theme's sprite files are uploaded by the panel with the same presigned `PUT`, the same `Content-Type` and `x-amz-tagging` headers, from the same origins, so they fit it as media does; the tile CLI is not a browser and sends no `Origin`. Reads never reach the bucket from a browser; the distribution's response headers policy (1.6.2) adds `Access-Control-Allow-Origin: *` to every response, so `Origin` stays out of the cache key.

### 1.5 How the API writes: instance role, no static keys

- The container obtains credentials from the instance role through the instance metadata service (IMDSv2). The AWS SDK default credential chain finds them with nothing configured. The secret (section 3.2) carries `AWS_REGION` and never carries `AWS_ACCESS_KEY_ID` or `AWS_SECRET_ACCESS_KEY`. No IAM user exists for the API.
- Requirement on the instances: metadata options `HttpTokens = required`, `HttpPutResponseHopLimit = 2`. A hop limit of 1 stops bridge-networked containers from obtaining an IMDSv2 token. Verify from inside any container on the fleet:

  ```sh
  TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 60")
  curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/iam/security-credentials/
  ```

  The second command prints the instance role name. (The link-local metadata address is the standard one every instance has; it is not an identifier of this deployment.)
- Locally, developers use their own profile (`AWS_PROFILE`); the same code path runs.
- SDK packages: `AWSSDK.S3`, `AWSSDK.SimpleEmailV2`, `AWSSDK.SecurityToken` (transitively), and `AWSSDK.CognitoIdentityProvider` for the admin TOTP check. Clients are singletons; region from `AWS_REGION`.
- Deletes (`DeleteObjects` after `ListObjectsV2` under `media/{id}/` for a media delete, `DeleteObject` for a route), tagging (`PutObjectTagging`, `DeleteObjectTagging`, `GetObjectTagging` at confirm and in the orphan chore), reads (`HeadObject`, `GetObject` at confirm), and the presigned upload URLs (`GetPreSignedURL` for `PUT` with the content type and the `x-amz-tagging` header signed) all use the same credentials. A browser's presigned `PUT` runs under the instance role's permissions, so the role needs `s3:PutObject` and `s3:PutObjectTagging` on `media/*`; both are within the existing grant.

### 1.6 CloudFront distribution

One distribution per environment in front of its bucket. Settings:

| Setting | Value |
|---|---|
| Origin | The bucket's S3 REST endpoint `<bucket>.s3.<region>.amazonaws.com` (not the website endpoint) with an origin access control of type S3, signing behaviour "always sign" (SigV4). The bucket policy in 1.3 names this distribution. Origin protocol: HTTPS only (implicit for S3 REST origins). |
| Origin Shield | On, region `<region>` (the bucket's region). |
| Origin connection attempts, timeout | 3, 10 s (defaults). |
| Behaviour | The default behaviour only. Path pattern `*`. No prefix has a behaviour of its own: HTTP range requests, which the PMTiles archives under `basemap/` and `maps/` are read with, are served by the default behaviour as it is (1.8 checks it). |
| Viewer protocol policy | `https-only`. |
| Allowed methods, cached methods | `GET, HEAD`; `GET, HEAD`. |
| Cache policy | Custom `wmsfo-<env>-cache`, section 1.6.1. |
| Origin request policy | None (nothing from the viewer request is forwarded to S3). |
| Response headers policy | Custom `wmsfo-<env>-headers`, section 1.6.2. |
| Compression | On (gzip and brotli). Applies to `application/json` and `image/svg+xml` automatically by content type; raster images are not compressed. |
| HTTP versions | HTTP/2 and HTTP/3. IPv6 on. |
| Custom error responses | `403`, `404`, `500`, `502`, `503`, `504`: error caching minimum TTL 1 s, no custom page, response code unchanged. |
| Price class | `PriceClass_100` (North America and Europe edges). |
| Alternate domain names and certificate | `<cdn-domain>` as configured for the distribution: either the CloudFront-assigned name or an alias with an ACM certificate in the N. Virginia region. Nothing in v2 depends on which. |
| Standard logging, real-time logs, WAF, geo restriction, default root object, field-level encryption | Off / none. |
| Invalidations | None, ever. `live/location.json` expires at the edge after 1 s by its own header; every other key is immutable and changes by getting a new URL. No IAM identity needs `cloudfront:CreateInvalidation`. |

#### 1.6.1 Cache policy `wmsfo-<env>-cache`

| Field | Value |
|---|---|
| Min TTL | 0 |
| Default TTL | 1 s (applies only to an object without `Cache-Control`; every v2 object has one) |
| Max TTL | 31,536,000 s |
| Headers in cache key | None |
| Query strings in cache key | None |
| Cookies in cache key | None |
| Gzip, brotli | Enabled, enabled |

The `s-maxage=1` on the live object is honoured (min 0, max 31,536,000 bracket it), so CloudFront and Origin Shield keep one copy per second and collapse concurrent misses into one origin read.

#### 1.6.2 Response headers policy `wmsfo-<env>-headers`

| Section | Value |
|---|---|
| Security headers | `X-Content-Type-Options: nosniff` (the content type options entry, override true); CloudFront refuses that header as a custom header |
| CORS | `Access-Control-Allow-Origin: *`; `Access-Control-Allow-Methods: GET, HEAD`; `Access-Control-Allow-Headers: *`; `Access-Control-Max-Age: 3600`; credentials off; override on |
| Custom headers, every other security header, server-timing, remove headers | None |


### 1.7 Verifying the CDN

Run from any machine after configuration and after every distribution change:

```sh
# live object: revalidates every second, CORS for the site origin, compressed
curl -sI -H "Origin: https://<site-domain>" -H "Accept-Encoding: br, gzip" https://<cdn-domain>/live/location.json
# expect: HTTP/2 200, content-type: application/json; charset=utf-8, cache-control: s-maxage=1, max-age=0,
#         access-control-allow-origin: *, content-encoding: br (or gzip),
#         x-content-type-options: nosniff, x-cache: Hit from cloudfront (on the second call within 1 s)

# an immutable object
curl -sI https://<cdn-domain>/snapshots/<sha256>.json
# expect: cache-control: public, max-age=31536000, immutable

# any origin gets the same header
curl -sI -H "Origin: https://example.org" https://<cdn-domain>/live/location.json | grep -i access-control-allow-origin
# expect: access-control-allow-origin: *

# http is refused
curl -sI http://<cdn-domain>/live/location.json | head -1
# expect: HTTP/1.1 403 Forbidden

# the bucket is not reachable directly
curl -sI https://<bucket>.s3.<region>.amazonaws.com/live/location.json | head -1
# expect: HTTP/1.1 403 Forbidden

# the upload CORS rule answers the panel's preflight
curl -si -X OPTIONS -H "Origin: https://<admin-domain>" -H "Access-Control-Request-Method: PUT" \
  -H "Access-Control-Request-Headers: content-type,x-amz-tagging" https://<bucket>.s3.<region>.amazonaws.com/media/test
# expect: access-control-allow-origin: https://<admin-domain>, access-control-allow-methods: PUT

# the lifecycle rules exist
aws s3api get-bucket-lifecycle-configuration --bucket <bucket>
# expect: wmsfo-media-pending (Tag state=pending, Expiration Days 1), wmsfo-media-orphaned (Tag state=orphaned, Expiration Days 7),
#         wmsfo-abort-multipart (no filter, AbortIncompleteMultipartUpload DaysAfterInitiation 1),
#         wmsfo-contact-inbox (Prefix contact-inbox/, Expiration Days 7)
```

### 1.8 Tracker maps: the tile CLI and the glyphs

The tracker and the route preview draw over a self-hosted OpenStreetMap basemap served from the CDN, so no third-party tile service is called: one tile package per bounding box, registered as a `tracker_map` row (contracts 4.5 Maps) and picked per event. The site reads the package from the snapshot (`event.trackerMap`, contracts 1.3): the vector archive at `<prefix>/tiles.pmtiles` and the optional terrain archive at `<prefix>/terrain.pmtiles` (raster-dem PMTiles in terrarium encoding, drawn as hillshade behind the terrain toggle), both read with HTTP range requests, and the labels' glyphs at `basemap/glyphs/{fontstack}/{range}.pbf`. The site has no basemap variable; the admin panel keeps `VITE_ROUTE_BASEMAP_URL` (contracts 8.4), `https://<cdn-domain>/basemap`, optional, for its theme preview and its bounding box editors.

**The tile CLI.** `wmsfo-api/tools/tiles` builds and uploads packages from an operator's machine; nothing heavy runs on the API hosts. It is a Node 22.13 (or later) script with its own `package.json` and `node --test` (the `lambdas/cognito-message` layout, section 9.1b), no npm dependency and no lockfile, and one external dependency, the `pmtiles` binary (go-pmtiles) on `PATH`, which it checks for with `pmtiles version` and prints the install line when missing. It talks to dev or prod by `WMSFO_API_BASE_URL` and an API key (`WMSFO_API_KEY`, a `wak_` key with the `maps` capability, and `events` as well for `build --event`, contracts 3.6, the credential the Agents page documents), reads the terrain tile source from `WMSFO_TILES_TERRAIN_URL` (`<elevation-tiles-url>`, a terrarium template ending in `{z}/{x}/{y}.png`), and, when the optional `WMSFO_PANEL_BASE_URL` (`https://<admin-domain>`) is set, ends an upload on the panel's maps page. `.dockerignore` at the repository root lists `tools/tiles/node_modules` and `tools/tiles/out`, so neither reaches the API image (the Dockerfile copies the whole tree). `tools/tiles/README.md` carries the same commands and variables.

```sh
cd tools/tiles && npm link   # once, for wmsfo-tiles on PATH; node cli.mjs works the same without it
export WMSFO_API_BASE_URL=https://<api-domain>  WMSFO_API_KEY=wak_...  WMSFO_TILES_TERRAIN_URL=<elevation-tiles-url>
export WMSFO_PANEL_BASE_URL=https://<admin-domain>   # optional

# build from an event's box (read through the API), from a file a panel box editor exported, or from a flag
wmsfo-tiles build --event 41 [--name <name>] [--no-terrain] [--max-zoom 8..15] [--terrain-max-zoom 8..15] [--build 20261001] [--dry-run] [--out out]
wmsfo-tiles build --bbox-file ./missoula.json [--name "Missoula valley"] ...
wmsfo-tiles build --bbox -114.75,46.35,-113.30,47.25 --name "Missoula valley" ...

# upload the package, confirm it, print the panel URL of the new map
wmsfo-tiles upload ./out/<packageKey>

# the maps the API knows
wmsfo-tiles list
```

`build` runs these steps:

1. Resolve the bounding box from exactly one source: the event (`--event`, `GET /admin/events/{id}`, its `trackerBbox`, the event's name the default `--name`), a file the panel exported (`--bbox-file`, the `{ name, bbox, maxZoom, terrainMaxZoom }` JSON both box editors offer under "Export for tile builder"; its zooms are the defaults of the two zoom flags), or `--bbox west,south,east,north` (with `--name`). Each side is 0.05 to 20 degrees, west below east, south below north. The operator never retypes a box.
2. Probe the newest daily basemap build with `HEAD https://build.protomaps.com/YYYYMMDD.pmtiles` (UTC dates), today first, walking back up to seven days; `--build YYYYMMDD` pins a date instead. The date becomes the map's `sourceBuild`.
3. `pmtiles extract <build> tiles.pmtiles --bbox=<west>,<south>,<east>,<north> --maxzoom=<max-zoom>` (`--max-zoom` 8 to 15, default 15; the package's `minZoom` is 0). `--dry-run` passes `--dry-run` to the binary, which prints the tile count and the bytes, and stops.
4. Unless `--no-terrain`: fetch the terrarium elevation tiles `{z}/{x}/{y}.png` of the box from the template in `WMSFO_TILES_TERRAIN_URL` for zoom 0 to `--terrain-max-zoom` (8 to 15, default 13), eight in flight with three retries each, into `terrain.mbtiles` through `node:sqlite` (metadata `name`, `format` `png`, `bounds`, `minzoom`, `maxzoom`, `type` `baselayer`; TMS rows), then `pmtiles convert terrain.mbtiles terrain.pmtiles` and remove the MBTiles file. Terrain is on by default and is the slow, large half: the Missoula valley at zoom 13 is about 173 MB and a long corridor is gigabytes. Every zoom level past 13 is about four times the terrain bytes of the level before it, so the valley at 15 is about 2.8 GB. The panel shows terrain as present or absent per map.
5. Write `manifest.json` (`{ name, bbox, minZoom, maxZoom, terrainMaxZoom, sourceBuild, packageKey }`) beside the archives under `./out/<packageKey>/` (`--out` names another base directory) and print the package key last (contracts 1.1: the SHA-256 of the canonical `{ bbox, minZoom, maxZoom, terrainMaxZoom }`, `terrainMaxZoom` null without terrain).

`upload` reads the manifest of the directory it is given and calls `POST /admin/maps` with its fields (`201` or `200` both carry the upload ids), streams each declared archive in 64 MB parts, the last one shorter, to the URLs `POST /admin/maps/{id}/parts` signs in batches of at most 100 part numbers (four parts in flight, three retries per part, each part's etag from the `ETag` header of its answer), calls `POST /admin/maps/{id}/complete` per archive with every part in order, then `POST /admin/maps/{id}/confirm`, which verifies the archives' headers and marks the map `ready`. Re-running after a failure resumes on the same pending row: the API hands back the open uploads. The objects land under `maps/{packageKey}/` with the headers of 1.2, immutable, and need no invalidation; a changed box or zoom range is a new package key. A `409 package_exists` means a ready map with the same box and zooms already exists: the CLI prints it from `GET /admin/maps` and exits 0. A `409 package_invalid` prints the archive and the failed check (`details.field`, `details.reason`) and exits 1. The last line is `<WMSFO_PANEL_BASE_URL>/maps` when that variable is set, else the map's id and name. A `429` is waited for `details.retryAfterSeconds` and retried once; any other error answer is printed as its code, message, and details on one line, exit 1. `wmsfo-tiles list` prints `GET /admin/maps` as a table: id, name, state, box, zooms, terrain, sizes, events.

**The glyphs, by hand, once.** The glyph set does not depend on any box. Copy it from the basemap build's font assets and upload it under `basemap/glyphs/`:

```sh
# the glyph set the MapLibre themes name, laid out as glyphs/{fontstack}/{range}.pbf
# (copied from the basemap build's font assets into ./glyphs)
aws s3 cp glyphs s3://<bucket>/basemap/glyphs --recursive \
  --content-type application/x-protobuf --cache-control "public, max-age=86400"
```

After replacing it, invalidate `/basemap/glyphs/*` on the distribution so the one day cache does not serve the old files.

**The seeded map.** `basemap/tiles.pmtiles` and `basemap/terrain.pmtiles` are uploaded by hand, outside the CLI (a bounded extract of `<basemap-build-url>` for the Missoula valley at zoom 0 to 15, and its terrain at zoom 0 to 15, about 2.4 GB, with `Cache-Control: public, max-age=86400`). The migration registers them as the "Missoula valley" row with prefix `basemap` (sql.md 6), every existing event's map from day one. They are the only map objects that are not immutable: the API never writes, tags, or deletes under `basemap/`, and deleting the seeded row leaves them in place; a replacement of either archive is an upload over the same key with the same `Cache-Control`, followed by an invalidation of `/basemap/*`. The sizes of a hand-uploaded package appear after the leader's next start or the nightly run (the API's map size measure, contracts 7.6), which HEADs the archives and records their lengths; until then the Maps page shows the size as not measured. The Maps page shows terrain from the map's terrain zoom setting, not from the size. A new box, the valley included, goes through the CLI as a new package.

Range requests and the `Access-Control-Allow-Origin: *` header of 1.6.2 need no distribution setting for any prefix; check with:

```sh
curl -sI -H "Range: bytes=0-16383" https://<cdn-domain>/basemap/tiles.pmtiles | head -1
# expect: HTTP/2 206
curl -sI -H "Range: bytes=0-126" https://<cdn-domain>/maps/<packageKey>/tiles.pmtiles | head -1
# expect: HTTP/2 206 (the 127 byte PMTiles header the API's confirm reads)
```

### 1.9 The load scenario

`wmsfo-api/tools/loadtest` is the k6 script the gateway's load feature runs against this API: one anonymous tracker visitor per virtual user, joined to `<service>:location` on the hub as the site does (contracts 2.3) and, only when a run asks for it with `pollFraction`, polling `live/location.json` on the CDN (1.9), reporting what it sees as k6 metrics. It runs on the gateway's generator instances, which hand it the run in `GATEWAY_LOAD_*` variables, and never in the API image; it carries no URL and no credential. Its library has no npm dependency and no lockfile and is tested offline with `node --test` (section 9.1d). The gateway runs the one-file bundle that `tools/loadtest/bundle.mjs` produces from `scenario.js` and its library, not the source tree. See `tools/loadtest/README.md` for the params, the metrics, and how to run one user by hand.

---

## 2. Database

### 2.1 Layout

One shared RDS PostgreSQL instance, reached at `<db-host>` (the instance endpoint or the RDS Proxy endpoint). Two databases, `wmsfo_dev` and `wmsfo_prod`. Two roles per database (sql.md 12): `wmsfo_migrate_<env>` owns it and runs migrations and the migration tool; `wmsfo_app_<env>` serves the API and can only select, insert, update, and delete. The master user is used once, to create the database and the roles.

### 2.2 Creating a database and roles

Run the statements of sql.md section 12 as `<db-master-user>` (roles, database, per-role timeouts), then the schema grants as `wmsfo_migrate_<env>`. No extension is required (plain `lat`/`lng`, no PostGIS). Dev and prod are identical apart from the `<env>` suffix.

### 2.3 Connection strings

Two values in the secret (sql.md 13); pool parameters are set in code, never in the string:

```
WMSFO_DB_CONNECTION            Host=<db-host>;Port=5432;Database=wmsfo_prod;Username=wmsfo_app_prod;Password=<app-password>;SSL Mode=Require;Trust Server Certificate=false
WMSFO_DB_MIGRATION_CONNECTION  Host=<db-host>;Port=5432;Database=wmsfo_prod;Username=wmsfo_migrate_prod;Password=<migrate-password>;SSL Mode=Require;Trust Server Certificate=false
```

- `Trust Server Certificate=false` means Npgsql validates the server certificate against the container's trust store. The API image installs the RDS certificate bundle into that store (section 9.1), so both the instance endpoint and the proxy endpoint validate.
- Pool sizing per sql.md 13: the API builds two pools from `WMSFO_DB_CONNECTION`, `App` (4 per node, application name `<service-name>`) and `Beacon` (3 per node, `<service-name>-beacon`), plus 2 migrate connections per node during boot. That is 7 connections per node: 84 at 12 nodes, 210 at 30, 700 at 100. The instance's `max_connections`, less what the other databases' users hold, must leave that room, plus 2 for each node that is booting.
- The API applies migrations on boot over the migrate connection under `pg_advisory_lock(hashtext('wmsfo_migrations'))` (sql.md 14.1); the first node to boot creates the schema.

### 2.4 Backups and snapshots

Automated backups are an instance-level setting and already cover both databases. Before the prod cut-over and before event night an operator takes a manual snapshot of the instance (`aws rds create-db-snapshot`), section 13 and section 11.1. After the event, another. Nothing in the API depends on backups.

---

## 3. Gateway: manifest, secret, internal listener

### 3.1 Manifest entries

Both entries are created once from the gateway dashboard (`PUT /mgmt/services/{name}` with an `ops-admin` login). The upsert mints the publish token that the gateway injects into the container as `GATEWAY_REALTIME_TOKEN`. CI never upserts; it calls only `deploy` (section 9.1).

Prod, `PUT /mgmt/services/wmsfo-api`:

```json
{
  "image": "<account-id>.dkr.ecr.<region>.amazonaws.com/wmsfo-api",
  "tag": "<sha>-prod",
  "port": 5000,
  "desiredStatus": "running",
  "envSecretRef": "<secret-name>",
  "includeInHealth": true,
  "realtimeAuthPath": "/realtime/authorize",
  "realtimeMessagePath": "/realtime/message",
  "realtimeAllowedOrigins": "https://<site-domain>",
  "realtimePresence": false
}
```

Dev, `PUT /mgmt/services/wmsfo-api-dev`:

```json
{
  "image": "<account-id>.dkr.ecr.<region>.amazonaws.com/wmsfo-api",
  "tag": "<sha>-dev",
  "port": 5000,
  "desiredStatus": "running",
  "envSecretRef": "<secret-name>",
  "includeInHealth": true,
  "realtimeAuthPath": "/realtime/authorize",
  "realtimeMessagePath": "/realtime/message",
  "realtimeAllowedOrigins": "https://<preview-site-domain>,http://localhost:5173",
  "realtimePresence": false
}
```

What each field does on this fleet:

| Field | Effect |
|---|---|
| `image`, `tag` | The reconciler resolves the tag to a digest on `deploy` and blue-greens every instance onto it. The `tag` in the upsert is the first image to run; later tags come from CI. |
| `port` | Container-internal. The API binds `http://0.0.0.0:5000` (from `ASPNETCORE_URLS` in the secret). Docker assigns the host port; the gateway routes `/<service>/*` to it. |
| `envSecretRef` | Name of the Secrets Manager secret whose flat JSON `SecretString` becomes the container env (section 3.2). Resolved at container create; a changed value blue-greens the container within about 60 s plus one reconcile loop. |
| `includeInHealth` | The service appears in the gateway's aggregated `GET /api/health` document with its own probe result, and `stop` or `delete` on it require `?force=true`. The gateway's own health status is always `up`, so a down API never fails the load balancer check in either environment. |
| `realtimeAuthPath` | Makes every `<service>:*` channel private; the gateway POSTs joins to the API (contracts 2.4). |
| `realtimeMessagePath` | Lets joined clients `SendToChannel`; the gateway POSTs messages to the API (contracts 2.5). |
| `realtimeAllowedOrigins` | Exact browser origins allowed to open the WebSocket to `/hub`. Only the site joins the hub. |
| `realtimePresence` | Off in both environments: presence events would expose beacon connection ids and identities to the public channel. |

The three realtime string fields and `realtimePresence` are tri-state on upsert (absent preserves, empty string clears, value sets). Nothing but the dashboard ever sends them.

Deploy response and completion: `POST /mgmt/services/<service>/deploy { "tag" }` answers `202 { deployId, service, tag, digest, status: "in_progress" }`. `GET /mgmt/deploys/{deployId}` answers `{ deploy: { status, ... }, instances: [...] }`; `deploy.status` is `in_progress`, then `done`, `partial`, or `failed`, with per-instance progress in `instances`. CI waits on it (section 9.1).

### 3.2 The container secret

One secret per environment. `SecretString` is a flat JSON object of strings, exactly the keys below, no nesting. The gateway turns it into the container env; the API reads it as configuration.

Dev value (contracts 8.1, with the platform's values filled in):

```json
{
  "ASPNETCORE_URLS": "http://0.0.0.0:5000",
  "WMSFO_ENV": "dev",
  "WMSFO_SERVICE_NAME": "wmsfo-api-dev",
  "WMSFO_DB_CONNECTION": "Host=<db-host>;Port=5432;Database=wmsfo_dev;Username=wmsfo_app_dev;Password=<app-password>;SSL Mode=Require;Trust Server Certificate=false",
  "WMSFO_DB_MIGRATION_CONNECTION": "Host=<db-host>;Port=5432;Database=wmsfo_dev;Username=wmsfo_migrate_dev;Password=<migrate-password>;SSL Mode=Require;Trust Server Certificate=false",
  "AWS_REGION": "<region>",
  "WMSFO_S3_BUCKET": "<bucket>",
  "WMSFO_CDN_BASE_URL": "https://<cdn-domain>",
  "WMSFO_PUBLIC_API_BASE_URL": "https://<api-domain>",
  "WMSFO_HUB_URL": "wss://<gateway-domain>/hub",
  "WMSFO_SITE_BASE_URL": "https://<preview-site-domain>",
  "WMSFO_GATEWAY_INTERNAL_URL": "http://<docker-bridge-ip>:8080",
  "WMSFO_CORS_ORIGINS": "https://<preview-site-domain>,https://<admin-dev-domain>,http://localhost:5173,http://localhost:5174",
  "WMSFO_TRUSTED_PROXY_HOPS": "2",
  "WMSFO_COGNITO_ISSUER": "https://cognito-idp.<region>.amazonaws.com/<pool-id>",
  "WMSFO_COGNITO_CLIENT_IDS": "<site-client-id>",
  "WMSFO_COGNITO_USER_POOL_ID": "<pool-id>",
  "WMSFO_COGNITO_ADMIN_ISSUER": "https://cognito-idp.<region>.amazonaws.com/<admin-pool-id>",
  "WMSFO_COGNITO_ADMIN_CLIENT_IDS": "<admin-client-id>",
  "WMSFO_COGNITO_ADMIN_USER_POOL_ID": "<admin-pool-id>",
  "WMSFO_ADMIN_GROUP": "admin",
  "WMSFO_EDITOR_GROUP": "editor",
  "WMSFO_CANVASSER_GROUP": "canvasser",
  "WMSFO_SIGNUP_BLOCK_SECRET_ID": "<signup-block-secret>",
  "WMSFO_SCAN_SALT": "<random string; salts the scan IP hash>",
  "WMSFO_SES_FROM_ADDRESS": "Western Montana Santa Flyover <alerts@<mail-domain>>",
  "WMSFO_SES_CONFIGURATION_SET": "wmsfo-dev",
  "WMSFO_CONTACT_NOTIFY_EMAIL": "contact-us@<mail-domain>[,<other-inbox>...]",
  "WMSFO_ALERT_SEND_PER_SEC": "10",
  "WMSFO_ENROLLMENT_ENCRYPTION_KEY": "<base64 of 32 random bytes>",
  "WMSFO_RECONCILE_TICK_MS": "1000",
  "WMSFO_LOG_LEVEL": "Information"
}
```

Prod differs in exactly these values:

| Key | prod value |
|---|---|
| `WMSFO_ENV` | `prod` |
| `WMSFO_SERVICE_NAME` | `wmsfo-api` |
| `WMSFO_DB_CONNECTION`, `WMSFO_DB_MIGRATION_CONNECTION` | `Database=wmsfo_prod` with `wmsfo_app_prod` and `wmsfo_migrate_prod` (rest identical) |
| `WMSFO_S3_BUCKET`, `WMSFO_CDN_BASE_URL`, `WMSFO_PUBLIC_API_BASE_URL` | the prod bucket, CDN, and API host |
| `WMSFO_SITE_BASE_URL` | `https://<site-domain>` |
| `WMSFO_CORS_ORIGINS` | `https://<site-domain>,https://<admin-domain>` |
| `WMSFO_COGNITO_ISSUER`, `WMSFO_COGNITO_CLIENT_IDS`, `WMSFO_COGNITO_USER_POOL_ID` | the prod people pool and its `wmsfo-site` client |
| `WMSFO_COGNITO_ADMIN_ISSUER`, `WMSFO_COGNITO_ADMIN_CLIENT_IDS`, `WMSFO_COGNITO_ADMIN_USER_POOL_ID` | the prod admin pool and its `wmsfo-admin` client |
| `WMSFO_SES_CONFIGURATION_SET` | `wmsfo-prod` |
| `WMSFO_SIGNUP_BLOCK_SECRET_ID` | the prod `<signup-block-secret>` |
| `WMSFO_ENROLLMENT_ENCRYPTION_KEY`, `WMSFO_SCAN_SALT` | a different random key and a different random salt |

Rules:

- `GATEWAY_REALTIME_TOKEN` is never in the secret; the gateway injects it.
- `WMSFO_FORCE_LEADER` is never in the secret; it exists only in local runs.
- No AWS access keys in the secret; credentials come from the instance role.
- Generating the enrollment key: `openssl rand -base64 32`.
- Finding `<docker-bridge-ip>` on an instance: `ip -4 -o addr show docker0 | awk '{print $4}' | cut -d/ -f1`. It is the same on every instance built from the same image; confirm on two instances before writing the secret.
- Creating the secret: `aws secretsmanager create-secret --name <secret-name> --secret-string file://secret.json` from an operator identity. The file never enters a repository.
- Changing any value: `aws secretsmanager put-secret-value --secret-id <secret-name> --secret-string file://secret.json`. The gateway sees the env drift within about 60 s and blue-green-replaces the container; no CI run is needed. A changed value therefore lands as a container restart, so change values outside the live window.
- The secret name must fall inside the resource scope of the instance role's existing `secretsmanager:GetSecretValue` grant; if that grant is scoped to a name prefix, the secret is created under that prefix (section 6.1).
- `<signup-block-secret>` is a second secret per environment, separate from `<secret-name>`: the API writes the block list to it and the sign-up gate reads it (api.md 4). The operator creates it once holding `[]`: `aws secretsmanager create-secret --name <signup-block-secret> --secret-string '[]'`. Its value is never edited by hand; a hand edit is overwritten by the leader within 5 minutes (api.md 13). Writing it is not a change to the container env, so it never restarts the container.

### 3.3 Internal listener

The API reaches the gateway on its own host at `WMSFO_GATEWAY_INTERNAL_URL` (`http://<docker-bridge-ip>:8080`) for three things, all with header `X-Gateway-Realtime-Token: <GATEWAY_REALTIME_TOKEN>`:

| Call | Used for | Cadence |
|---|---|---|
| `POST /internal/publish` | the `location` event after every live-object write (contracts 2.6) | about 1/s while live; budget 50/s per instance |
| `GET /internal/leader` | leadership for chores (contracts 7.5) | every 2 s, 1 s timeout |
| `GET /internal/presence/<service>:ingest` | `hubConnected` on the beacon responses | once per `GET /admin/beacons` or `GET /admin/beacons/{id}` |

The hostname `gateway` does not resolve inside containers; the URL always comes from the secret. The listener is not routed by the load balancer and is unreachable from outside the instance.

### 3.4 The API's two public URLs

- `https://<gateway-domain>/<service>/<path>`: the gateway's YARP route strips `/<service>` and forwards to the container's host port. Every service on the fleet is reachable this way.
- `https://<api-domain>/<path>`: an ALB listener rule with a host-header condition on `<api-domain>` and a URL rewrite that prefixes the path with `/<service>` before forwarding to the gateway target group (section 7). The container sees the same bare path either way, and the same two proxy hops (`WMSFO_TRUSTED_PROXY_HOPS = 2`: the load balancer and the gateway proxy).

The callback paths `/realtime/authorize` and `/realtime/message` are reachable through both public URLs like every other route; the API's `X-Forwarded-*` check (contracts 3.5) answers `404` to anything that came through a proxy. Step 3 of the pre-event runbook (11.1) confirms whether the gateway refuses these paths on its public listener; a callback token is a later gateway feature.

### 3.5 Deploy semantics the runbooks rely on

- A deploy is a blue-green replacement on every instance: the old container keeps serving until the new one answers `200` on `GET /api/health`, which happens after migrations complete and the node's cache has loaded (contracts 4.1). Fleet capacity never dips.
- On a first create there is no old container; requests reaching the instance answer `503` until the new container is healthy.
- `POST /mgmt/services/<service>/rollback` redeploys the previous digest with the same mechanism.
- `POST /mgmt/services/<service>/restart` recreates the container fleet-wide (same digest); use it after a secret change if waiting for drift detection is not wanted.
- Container logs go to CloudWatch group `/gateway/services/<service>`, one stream per instance, 30-day retention set by the gateway.

### 3.6 The beacon services

The simulator beacon (contracts 9.5) is one more manifest service, a Node 22 container on port 3000, deployed exactly like the API (CI builds to ECR and calls `deploy`; the manifest entry is created once from the dashboard). It does not join the hub as a browser, so it carries no realtime fields: every node joins the service's own public channel `<service>:control` from Node and the control routes publish a `changed` hint to it through `POST /internal/publish` (simulator-beacon.md 2), which a manifest service may do on its own channels with no realtime field set; it runs on every instance like any service and elects its single worker through `GET /internal/leader` (contracts 7.5), because a replay must run once per fleet, not once per node. The follower nodes serve only the health probe and its control API, which forwards start and stop to the state document the leader watches.

The legacy beacon is not a fleet service. It is one systemd service on one host on the operator's network (`legacy-beacon/docs/legacy-beacon.md` 7), configured by an environment file on that host, holding the `wbk_` key of the beacon named `legacy` in each environment and posting each polled fix to both hubs; it has no manifest entry, secret, ECR repository, or deploy workflow.

| Entry | Image | Port | Secret keys (flat JSON, one secret per environment) |
|---|---|---|---|
| `simulator-beacon-dev` (no prod entry: the simulator is a test beacon and is never registered in prod) | `<account-id>.dkr.ecr.<region>.amazonaws.com/simulator-beacon:<sha>-dev` | 3000 | `SIM_ENV`, `SIM_API_BASE_URL` (the WMSFO API), `SIM_API_KEY` (a `wak_` key with the `events` capability, minted in the panel), `SIM_BEACON_KEY` (the `wbk_` key of the beacon named `simulator`), `SIM_HUB_URL`, `SIM_INGEST_CHANNEL`, `SIM_GATEWAY_INTERNAL_URL`, `SIM_COGNITO_ISSUER` (the admin pool), `SIM_COGNITO_CLIENT_IDS` (`wmsfo-simulator`), `SIM_ADMIN_GROUP`, `SIM_CORS_ORIGINS` (the control page origins), `SIM_LOG_LEVEL` |

`GATEWAY_REALTIME_TOKEN` is injected by the gateway once the entry has been upserted from the dashboard; the simulator uses it for `/internal/leader` and for `POST /internal/publish` on its own control channel. Health: `GET /api/health`, `200` once the worker loop is running (leader or follower). The simulator has no database: it keeps its working state in its beacon state document through the API (contracts 9.5).

---

## 4. Identity: Cognito

### 4.1 Pools

Four user pools, created once each: the people pools `wmsfo-dev` and `wmsfo-prod` (the site's `wmsfo-site` client, self sign-up on) and the admin pools `wmsfo-admin-dev` and `wmsfo-admin-prod` (the panel's `wmsfo-admin` client, self sign-up off, the `admin` and `editor` groups). Settings, identical except where the table says otherwise:

| Setting | Value |
|---|---|
| Sign-in | Email as username (`UsernameAttributes = email`), case-insensitive usernames |
| Self sign-up | People pools: on, the hosted UI offers sign-up and the site's sign-in link leads there. Admin pools: off (`AllowAdminCreateUserOnly`), every account is created by an operator and invited by email; the admin panel's sign-in page never offers sign-up |
| Verification | Email, code, sent by Cognito's default sender (no SES integration for pool mail in v1) |
| Custom message trigger | Every pool: the Lambda `wmsfo-cognito-message-<env>` (section 9.1a) as the Custom Message trigger. It renders the account emails (sign-up and resend code, password reset code, email change and verify code, admin invite) in the layout of the API's emails, `templates/email/_layout.html`, and returns the event unchanged on any failure so Cognito sends its default message |
| Pre sign-up trigger | Both people pools: the environment's sign-up gate Lambda `<signup-gate-function>` (sections 6.2b, 9.1c). On a self sign-up (`PreSignUp_SignUp`, `PreSignUp_ExternalProvider`) it first reads the block list in `<signup-block-secret>` (written by the API, 3.2) and refuses an address that matches an entry with "This address cannot sign up here.", which Cognito returns as `UserLambdaValidationException`, so no verification email is sent; when the block list cannot be read it logs and lets the sign-up through, and the API's first-sight check refuses a blocked address later (contracts 3.1). Dev then adds the invitation list: the dev people pool `wmsfo-dev` refuses an email that is not on the allow list in `<allowlist-secret>` with "This site is by invitation. Ask the operator to add your address.", and refuses every sign-up with "Sign-up is unavailable right now. Try again later." when that list cannot be read. The gate passes an operator-created user (`PreSignUp_AdminCreateUser`) unchanged and never auto-confirms or auto-verifies. The admin pools have no Pre sign-up trigger |
| Required attributes | `email` |
| Password policy | 8 characters minimum (12 until 2026-10-22), no composition rules, temporary passwords valid 7 days |
| MFA | Optional, TOTP only, SMS off. Members of `admin` and `editor` enrol TOTP; the API refuses panel requests from users without TOTP (`403 mfa_required`, api.md 6.3) |
| Account recovery | Email only |
| Deletion protection | On (prod) |
| Feature plan | Essentials on every pool; Lite is not in use. Cost in section 15 |
| Advanced security | Off (no plus tier features are used) |
| Hosted UI domain | One prefix per pool under `auth.<region>.amazoncognito.com`, each the pool's name plus a short suffix that makes it unique in the region (`wmsfo-dev-<suffix>`, `wmsfo-admin-dev-<suffix>`, and the prod pair); `<cognito-prefix>` stands for whichever pool is meant |
| Hosted UI version | Managed login (domain `ManagedLoginVersion = 2`) with a managed login style assigned to each app client, Cognito-provided values. Its pages carry labelled inputs and a "Change password" first-login step; the classic hosted UI is not used |
| Groups | Admin pools only: `admin` (precedence 0, no role), `editor` (precedence 1, no role), `canvasser` (precedence 2, no role; QR codes and places only, contracts 4.5a). The people pools have no groups and the API ignores any group claim on a people-pool token |

### 4.2 App clients

Per contracts 3.1. `wmsfo-site` lives on the people pool, `wmsfo-admin` on the admin pool. Both public, no secret, authorization code grant with PKCE, scopes `openid email profile`, `ALLOW_REFRESH_TOKEN_AUTH` and `ALLOW_USER_SRP_AUTH`; the dev admin pool's `wmsfo-admin` client additionally has `ALLOW_USER_PASSWORD_AUTH` for the end-to-end test harness (a dedicated test admin and a test editor with TOTP, their secrets in CI), never the prod clients; token revocation on, `PreventUserExistenceErrors = ENABLED`.

| Client | Callback URLs | Sign-out URLs | Refresh token |
|---|---|---|---|
| `wmsfo-site` | none needed: the site signs in through the Cognito API (SRP), never the hosted UI; the registered URLs stay harmless | none | 30 days |
| `wmsfo-admin` | prod: `https://<admin-domain>/auth/callback`; dev: `https://<admin-dev-domain>/auth/callback`, `http://localhost:5174/auth/callback` | same pattern | 1 day |
| `wmsfo-simulator` (the dev admin pool, until the prod admin pool exists) | `https://<simulator-domain>/auth/callback`, `http://localhost:5175/auth/callback` | same pattern | 1 day |

ID and access tokens 60 minutes. The `wmsfo-admin` client also carries scope `aws.cognito.signin.user.admin` for the panel's in-place TOTP enrolment. The `wmsfo-simulator` client is a second public client on the admin pool for the simulator beacon's control page; only members of `admin` may use it, which the simulator checks on the token's groups. There is one control page, so there is one such client. The prod admin pool does not exist yet, so the page and the service's token check use the dev admin pool. When the prod admin pool is created, create the `wmsfo-simulator` client on it and switch the page's `VITE_COGNITO_*` values and the service's `SIM_COGNITO_ISSUER` and `SIM_COGNITO_CLIENT_IDS` over to it (section 18).

### 4.3 Operator procedure for admins

1. An operator creates the user in the admin pool (`AdminCreateUser` with email delivery: Cognito emails a temporary password) and adds it to group `editor` (content, media, sponsors, publish) or `admin` (everything).
2. The admin signs in through the panel, sets a password on the managed login's first-login step, and lands on the panel's TOTP setup page (the API answers `403 mfa_required` until `SOFTWARE_TOKEN_MFA` is enabled on the user).
3. After enrolling, the admin signs out and back in with a code. A user without a group sees "this account has no role".

Removing or changing a role: edit the groups; the API sees the change on the next token (up to 60 minutes) and immediately if the token is revoked. A person in both groups is an admin.

---

## 5. Email: SES

| Item | Value |
|---|---|
| Identity | Domain identity `<mail-domain>` with Easy DKIM (2048-bit), three CNAME records at the DNS host; a custom MAIL FROM subdomain `mail.<mail-domain>` with its MX and SPF TXT records |
| Sender | `WMSFO_SES_FROM_ADDRESS` = `Western Montana Santa Flyover <alerts@<mail-domain>>`; `contact_received` uses the same sender with `Reply-To` set to the contact's address |
| Configuration sets | `wmsfo-dev`, `wmsfo-prod`; event destination: SNS topic `<ses-events-topic>` for `BOUNCE`, `COMPLAINT`, `REJECT`, `RENDERING_FAILURE`, subscribed by `<inbox-address>` |
| Suppression | Account-level suppression list on for bounces and complaints. The API does nothing further in v1 (contracts 7.8) |
| Sandbox | The account has production access, so mail reaches any recipient in both environments |
| Quota | The sending rate must be at or above `WMSFO_ALERT_SEND_PER_SEC` (10) and the daily quota above 100,000 (one alert to about 20,000 recipients, three times per December). The account's rate is 14 per second and its daily quota 50,000, so a quota increase is an operator to-do (section 18); check both in the console the week before the event |
| Dev | The dev API sends real mail through the same identity with the `wmsfo-dev` configuration set, and only to the allow list: a notify on dev emails the verified dev subscribers whose addresses are on it, and SES refuses a send to any other address with an access denied error |

Cognito pool mail (section 4.1) sends through the same SES identity: both pools use `DEVELOPER` sending with the identity as `SourceArn`, `From` = `Western Montana Santa Flyover <no-reply@<mail-domain>>`, and the environment's configuration set, and an identity policy on `<mail-domain>` lets `cognito-idp.amazonaws.com` send, conditioned on the account and the pool ARNs. The Custom Message Lambda supplies the subject and the HTML body. Those bodies use the same layout and the same CDN logo, `email/<sha256>.png`, which the API's boot migrator writes. The trigger's templates, all HTML only:

| Trigger source | Template | Subject |
|---|---|---|
| `CustomMessage_SignUp`, `CustomMessage_ResendCode` | `account_signup_code` | Your Western Montana Santa Flyover code |
| `CustomMessage_ForgotPassword` | `account_reset_code` | Reset your Western Montana Santa Flyover password |
| `CustomMessage_UpdateUserAttribute`, `CustomMessage_VerifyUserAttribute` | `account_email_code` | Confirm your email address |
| `CustomMessage_AdminCreateUser` | `account_admin_invite` | Your Western Montana Santa Flyover admin account |

Any other trigger source is returned untouched.

The instance role's SES permission is section 6.

**The dev allow list.** One list in `<allowlist-secret>` decides who can use dev: the dev people pool's Pre sign-up trigger refuses everyone else (4.1), and dev mail reaches no one else. The second is enforced by IAM, not by the API: the instance role's SES grant (6.1) is two statements, `SesSendProd` (the identity and the `wmsfo-prod` configuration set, no condition) and `SesSendDevAllowList` (the `wmsfo-dev` configuration set only, with `"Condition": { "ForAllValues:StringLike": { "ses:Recipients": [ <the entries, lowercased, in list order> ] } }`). A dev send names the `wmsfo-dev` configuration set, so it is allowed only when every recipient matches an entry. The list is a JSON array of full addresses (`someone@example.com`) and patterns where `*` matches any run of characters (`*@example.com`, `name+*@example.com`); entries do not use `?`, which IAM's `StringLike` reads as one character and the trigger reads literally. An empty array is legal: dev then sends nothing. The dev sign-up gate Lambda rewrites `SesSendDevAllowList` from the list every 5 minutes (6.2b), so an edit to the secret reaches sign-up within 60 seconds and mail within about 5 minutes. Cognito pool mail is sent by Cognito under the identity policy above, not by the instance role, so the codes of a signed-up dev person are unaffected.

**Inbound mail.** `contact-us@<mail-domain>` is the operator's own mailbox and is always one of the addresses in the API's `WMSFO_CONTACT_NOTIFY_EMAIL` list, so it and the `contact_message` table keep a record of every contact form message. The list may name further inboxes (one email to all of them, reply-to the sender). The site settings' `contactEmail` (the contact section's mailto) is the address shown to visitors and may be any of those inboxes; mail sent straight to an address other than `contact-us@<mail-domain>` reaches only that inbox. The mailboxes are hosted on Zoho Mail: the apex MX points at Zoho, and SES receives nothing. The apex SPF record is a single record naming both Zoho and SES (`include:zohomail.com include:amazonses.com`); a second SPF record would invalidate both, so a new sender is merged into it. Zoho signs with its own DKIM selector beside the SES ones, and the SES MAIL FROM subdomain keeps its own MX for bounces. The mailbox credentials live in the secrets manager (`wmsfo-contact-us-mailbox`, and `wmsfo-admin-mailbox` for `admin@<mail-domain>`). A new notify address must exist in Zoho before it goes into `WMSFO_CONTACT_NOTIFY_EMAIL`, or the notification bounces and the bounce counts against the SES account.

---

## 6. IAM

### 6.1 Instance role

The fleet's instance role already grants S3 full access, Secrets Manager read, SNS full access, ECR read, and CloudWatch logs. Additions for v2, as one inline policy `wmsfo-api`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Sid": "SesSendProd", "Effect": "Allow", "Action": ["ses:SendEmail", "ses:SendRawEmail"],
      "Resource": ["arn:aws:ses:<region>:<account-id>:identity/<mail-domain>",
                   "arn:aws:ses:<region>:<account-id>:configuration-set/wmsfo-prod"] },
    { "Sid": "SesSendDevAllowList", "Effect": "Allow", "Action": ["ses:SendEmail", "ses:SendRawEmail"],
      "Resource": "arn:aws:ses:<region>:<account-id>:configuration-set/wmsfo-dev",
      "Condition": { "ForAllValues:StringLike": { "ses:Recipients": ["<the allow list entries>"] } } },
    { "Effect": "Allow", "Action": "ses:GetAccount", "Resource": "*" },
    { "Effect": "Allow", "Action": "cognito-idp:AdminGetUser",
      "Resource": ["arn:aws:cognito-idp:<region>:<account-id>:userpool/<admin-pool-id>",
                   "arn:aws:cognito-idp:<region>:<account-id>:userpool/<pool-id>"] },
    { "Effect": "Allow", "Action": ["cognito-idp:DescribeUserPool", "cognito-idp:UpdateUserPool"],
      "Resource": ["arn:aws:cognito-idp:<region>:<account-id>:userpool/<pool-id>"] },
    { "Sid": "WmsfoPeople", "Effect": "Allow",
      "Action": ["cognito-idp:AdminUserGlobalSignOut", "cognito-idp:AdminDeleteUser"],
      "Resource": ["arn:aws:cognito-idp:<region>:<account-id>:userpool/<pool-id>"] },
    { "Sid": "WmsfoSignupBlocks", "Effect": "Allow", "Action": "secretsmanager:PutSecretValue",
      "Resource": ["arn:aws:secretsmanager:<region>:<account-id>:secret:<signup-block-secret>-*",
                   "arn:aws:secretsmanager:<region>:<account-id>:secret:<signup-block-secret-prod>-*"] }
  ]
}
```

The first two statements are the SES grant of section 5, written by the dev sign-up gate Lambda (6.2b) and not edited by hand: it reads the list in `<allowlist-secret>`, rewrites exactly these two statements, and leaves every other statement and their order alone. Before its first run the policy holds the earlier single statement with no Sid (the two actions on the identity and both configuration sets); the first run replaces it with the pair in its place, and later runs find the pair by Sid. The `cognito-idp:AdminGetUser` statement is required and lists the admin pool ARN and the people pool ARN of each environment: the API's admin TOTP check calls `AdminGetUser` on the admin pool, and the person upsert calls it on the people pool (`WMSFO_COGNITO_USER_POOL_ID`) the first time it sees a `sub` with no row (contracts 3.1). Without the people pool grant every new person's first request answers `500 internal_error` and no row is written; people who already have a row are unaffected, because the hot path never calls Cognito. The `DescribeUserPool` statement lists the people pool ARN of each environment, the pool `WMSFO_COGNITO_ISSUER` names: the `sign_ups_open` setting's write calls `DescribeUserPool` and then `UpdateUserPool` on it to open or close self sign-up (api.md 6.5), and the boot drift check calls `DescribeUserPool`. Without it the write answers `502 upstream_failed` and the setting keeps its value. `WmsfoPeople` lists the people pool ARN of each environment (`WMSFO_COGNITO_USER_POOL_ID`): the API removes a person's sign-in itself when an admin deletes the person, calling `AdminUserGlobalSignOut` and then `AdminDeleteUser` before it deletes the row (contracts 4.5), so no console step follows a delete. Without it every person delete answers `502 upstream_failed` and nothing is deleted. `WmsfoSignupBlocks` lists the dev and the prod `<signup-block-secret>` (`WMSFO_SIGNUP_BLOCK_SECRET_ID`): the API writes the block list there after every block write and from the leader's 5 minute sync (api.md 4, 13). `GetSecretValue`, which the API calls first to skip an unchanged value, is already granted on every secret. Without the statement every publish logs `wmsfo_signup_block_publish_failed` and the requests still succeed; blocked addresses are then refused at first sight only (contracts 3.1). The existing `secretsmanager:GetSecretValue` grant is scoped to `secret:*`, so `<secret-name>` and `<signup-block-secret>` need no prefix. The S3 grant is already broader than contracts 8.6 asks (it covers the object, tagging, list, and presign needs of the media pipeline); narrowing it is a fleet-wide change outside this design. The tracker maps and themes need no IAM change: the same grant covers the multipart calls on `maps/*` (`CreateMultipartUpload`, the presigned `UploadPart`, `CompleteMultipartUpload`, `AbortMultipartUpload`, `ListMultipartUploads`), the ranged reads, and the writes and deletes on `themes/*`.

### 6.2 CI role

One IAM role `<oidc-role-arn>` trusted by GitHub's OIDC provider for repository `wmsfo-api`, branches `dev` and `main`, with `ecr:GetAuthorizationToken` on `*` and push permissions (`ecr:BatchCheckLayerAvailability`, `InitiateLayerUpload`, `UploadLayerPart`, `CompleteLayerUpload`, `PutImage`, `BatchGetImage`) on the `wmsfo-api` repository. The two beacon repositories (`simulator-beacon`, `legacy-beacon`) use the same role: its trust policy also names their `dev` and `main` refs and their `dev` and `prod` environments, and its ECR grant also covers their repositories. No access keys in GitHub.

### 6.2a Custom Message Lambda

The function `wmsfo-cognito-message-<env>` (Node.js 22, handler `index.handler`, 128 MB, 5 s timeout) runs as its own execution role with only the `AWSLambdaBasicExecutionRole` managed policy (its log group). It calls no AWS API. Each pool invokes it through a resource-based permission for `cognito-idp.amazonaws.com` scoped to that pool's ARN. The CI role (6.2) additionally holds `lambda:UpdateFunctionCode` and `lambda:GetFunctionConfiguration` on the dev function's ARN, `arn:aws:lambda:<region>:<account-id>:function:<cognito-message-function>`.

### 6.2b Sign-up gate Lambda

One function per environment, `<signup-gate-function>` (Node.js 22, handler `index.handler`, 128 MB, 10 s timeout), the same code from `lambdas/signup-gate/`. The dev function keeps its name `wmsfo-dev-gate`; the prod function is `wmsfo-signup-gate-prod`. Each runs as its own execution role with the `AWSLambdaBasicExecutionRole` managed policy (its log group) and one inline policy. The dev role's:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "secretsmanager:GetSecretValue",
      "Resource": ["arn:aws:secretsmanager:<region>:<account-id>:secret:<allowlist-secret>-*",
                   "arn:aws:secretsmanager:<region>:<account-id>:secret:<signup-block-secret>-*"] },
    { "Effect": "Allow", "Action": ["iam:GetRolePolicy", "iam:PutRolePolicy"],
      "Resource": "arn:aws:iam::<account-id>:role/<instance-role>" }
  ]
}
```

The prod role's holds only the read of its block secret:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "secretsmanager:GetSecretValue",
      "Resource": "arn:aws:secretsmanager:<region>:<account-id>:secret:<signup-block-secret-prod>-*" }
  ]
}
```

It is invoked two ways:

- **Pre sign-up**, by the environment's people pool through a resource-based permission for `cognito-idp.amazonaws.com` scoped to that pool's ARN, one permission per pool (4.1). It reads the block list, then on dev the invitation list, each kept for 60 seconds in its own cache entry. A blocked address is refused before the invitation list is read. A block secret that cannot be read or parsed logs `{ "msg": "signup_gate", "check": "blocks", "error": <the error name> }` and the sign-up continues; the invitation list fails closed as before. One JSON log line per call carries the trigger source, `allowed`, and on a refusal `refusedBy` (`blocks` or `allowlist`), never the address.
- **SES sync**, dev only, by an EventBridge schedule `rate(5 minutes)` with the constant input `{"action":"sync-ses"}` (the schedule's own role holds `lambda:InvokeFunction` on the function). It reads the invitation list and the instance role's inline policy `wmsfo-api`, rewrites `SesSendProd` and `SesSendDevAllowList` (6.1), and calls `PutRolePolicy` only when the document changed. One JSON log line `{ action, changed, entries }` per run; any failure throws, so the function's `Errors` metric shows a failing sync. Prod has no schedule, and the handler reads the SES variables only when this action runs.

Environment variables:

| Variable | dev | prod |
|---|---|---|
| `BLOCKLIST_SECRET_ID` | the dev `<signup-block-secret>` | `<signup-block-secret-prod>` |
| `ALLOWLIST_SECRET_ID` | `<allowlist-secret>` | not set: no invitation list |
| `SES_ROLE_NAME` | `<instance-role>` | not set |
| `SES_POLICY_NAME` | `wmsfo-api` | not set |
| `SES_SEND_RESOURCES_PROD` | comma separated: the identity ARN and the `wmsfo-prod` configuration set ARN | not set |
| `SES_SEND_RESOURCE_DEV` | the `wmsfo-dev` configuration set ARN | not set |

The optional `ALLOWLIST_TTL_SECONDS` overrides the 60 second cache of both lists. The CI role (6.2) additionally holds `lambda:UpdateFunctionCode` and `lambda:GetFunctionConfiguration` on `arn:aws:lambda:<region>:<account-id>:function:<signup-gate-function>` of each environment.

### 6.3 Operators

Operators use their own IAM identities for the console and the CLI steps in the runbooks. The RDS master credentials live in Secrets Manager under the instance's managed secret and are used only for section 2.2.

---

## 7. DNS, domains, load balancer

| Name | Record | Target |
|---|---|---|
| `<site-domain>`, `www.` variant | as Vercel instructs (A or CNAME) | Vercel production project |
| `<preview-site-domain>` | Vercel-assigned | Vercel preview project |
| `<admin-domain>`, `<admin-dev-domain>` | Vercel-assigned or CNAME | Vercel admin projects |
| `<api-domain>` (prod), dev API host | CNAME | the gateway load balancer |
| `<cdn-domain>` | CloudFront-assigned name, or CNAME to it with an ACM certificate | the distribution |
| `<cognito-domain>` | Cognito-managed | hosted UI |
| `<mail-domain>` DKIM, MAIL FROM | CNAME, MX, TXT | SES (section 5) |

Load balancer listener rules, one per API host, in this order before the default rule:

| Condition | Transform | Target |
|---|---|---|
| host-header `<api-domain>` (prod) | URL rewrite `^/(.*)$` to `/wmsfo-api/$1` | gateway target group |
| host-header dev API host | URL rewrite `^/(.*)$` to `/wmsfo-api-dev/$1` | gateway target group |

Each host has its own ACM certificate attached to the HTTPS listener. Idle timeout on the listener at or above 60 s (contracts 2.2). Nothing else changes on the load balancer.

---

## 8. Hosting: Vercel

| Project | Repository, branch | Framework | Env vars |
|---|---|---|---|
| Public site, production | `santa`, `main` | Vite | contracts 8.3 prod set |
| Public site, preview | `santa`, `dev` (a second project with `dev` as its production branch) | Vite | contracts 8.3 dev set |
| Admin panel | `wmsfo-admin-panel`, `main` | Vite | contracts 8.4 prod set |
| Admin panel, dev | `wmsfo-admin-panel`, `dev` (a second project with `dev` as its production branch) | Vite | contracts 8.4 dev set |
| Simulator control page | `simulator-beacon`, `main` (root `web/`); the only one, there is no dev page | Vite | its design's `VITE_` set: the dev simulator's API base URL, the admin pool authority, domain, and `wmsfo-simulator` client id (the dev admin pool until the prod one exists) |

Settings on every project: framework preset Vite, output `dist`, SPA rewrite (`/(.*)` to `/index.html`) in `vercel.json`, headers `X-Content-Type-Options: nosniff` and `Referrer-Policy: strict-origin-when-cross-origin`, no serverless functions, no Vercel analytics injection. Preview deployments for pull requests are on; their origins are not in any allow list, so the hub and CDN CORS refuse them and the API refuses their `Authorization` origins. That is intended: pull request previews render from the CDN objects only.

---

## 9. CI/CD

### 9.1 API

A push whose head commit message carries `[skip ci]` (the doc recopies) runs no workflow, so a branch promoted with such a head does not deploy until the next push without it.

`wmsfo-api/.github/workflows/deploy.yml`, per api.md 19: test, contract check, OIDC assume role, multi-arch build and push `wmsfo-api:<sha>-<env>`, deploy call, wait for `done`. The deploy job runs for pushes to `dev` (environment `dev`, service `wmsfo-api-dev`) and `main` (environment `prod`, service `wmsfo-api`); the beacon workflows (9.2a) deploy from `dev` only until their prod entries exist. Environment secrets (contracts 8.2): `AWS_ROLE_ARN`, `ECR_REPOSITORY`, `GATEWAY_BASE_URL`, `GATEWAY_TOKEN_URL`, `GATEWAY_CLIENT_ID`, `GATEWAY_CLIENT_SECRET`, `GATEWAY_SERVICE_NAME`. The image installs the RDS certificate bundle (api.md 18) so `Trust Server Certificate=false` validates.

The deploy client credential is the existing CI app client on the ops pool with scope `mgmt/deploy`; it cannot upsert the manifest, which is the intended limit.

### 9.1a Cognito Custom Message Lambda

`wmsfo-api/.github/workflows/cognito-message.yml` runs on pull requests and on pushes to `dev` and `main` that touch `lambdas/**` or `templates/email/**`: `node scripts/check-no-infra.mjs` and `node --test lambdas/cognito-message`. On a push to `dev` or `main` it zips `lambdas/cognito-message/` with `templates/email/` (without `_golden/`) and runs `aws lambda update-function-code` through the OIDC role of 6.2, the account id masked, with the function name from the branch's environment secret `COGNITO_MESSAGE_FUNCTION` (`dev` updates the dev function, `main` the prod function). The function's environment variables: `CDN_BASE_URL` (the logo URL's base, as `WMSFO_CDN_BASE_URL`), `SITE_BASE_URL` (the layout's site link), and `PANEL_BASE_URL` (the invite's Sign in button). The handler writes one JSON log line per call with the trigger source and the template, never the address or the code.

### 9.1c Sign-up gate Lambda

`wmsfo-api/.github/workflows/signup-gate.yml` runs on pull requests and on pushes to `dev` and `main` that touch `lambdas/signup-gate/**`: `node scripts/check-no-infra.mjs` and `node --test lambdas/signup-gate`. The folder has the layout of `lambdas/cognito-message/`: an ES module, no npm dependency, no lockfile, no bundler; the AWS SDK v3 clients come from the Node 22 runtime and the tests inject them, so they run offline. On a push to `dev` or `main` it zips `lambdas/signup-gate/` and runs `aws lambda update-function-code` through the OIDC role of 6.2, the account id masked, with the function name from the branch's environment secret `SIGNUP_GATE_FUNCTION` (`dev` updates the dev function, `main` the prod function); the steps skip while the secret is empty, as in 9.1a.

### 9.1b Tile CLI

`wmsfo-api/.github/workflows/tiles.yml` runs on pull requests and on pushes to `dev` and `main` that touch `tools/tiles/**`: `node scripts/check-no-infra.mjs`, then `node --test tools/tiles` on Node 22, beside the lambda's workflow (9.1a). There is no install step: the CLI has no npm dependency and no lockfile, and its tests are offline (`fetch` replaced, the `pmtiles` spawn injected). It deploys nothing: the CLI runs on an operator's machine (1.8) and is not part of the API image.

### 9.1d Load scenario

`wmsfo-api/.github/workflows/loadtest.yml` runs on pull requests and on pushes to `dev` and `main` that touch `tools/loadtest/**`: `node scripts/check-no-infra.mjs`, then `node --test tools/loadtest` on Node 22, beside the tile CLI's workflow (9.1b). There is no install step and no k6 in CI: the script has no npm dependency and no lockfile, and its tests are offline (a fake socket and a fake GET driven through the same session functions the script uses). It deploys nothing: the script runs on the gateway's generator instances (1.9) and is not part of the API image.

### 9.2 Site and admin panel

Vercel git integration; no workflow file is required. Each repository has a `ci.yml` that runs type checks, unit tests, and the vendored-contracts check (contracts 13) on every push and pull request, so a red check blocks a merge before Vercel deploys it.

### 9.2a The beacon services

`simulator-beacon/.github/workflows/deploy.yml` mirrors the API's: `npm ci`, the contracts check, `npm test`, `tsc --noEmit`, OIDC assume role, `docker buildx build --platform linux/arm64,linux/amd64` pushed as `<repo>:<sha>-<env>`, then the gateway `deploy` call and the wait. The simulator has a dev service only. Its `web/` is deployed by Vercel's git integration from `main`, one project.

### 9.3 Red-Nose

`red-nose/.github/workflows/android.yml` per red-nose.md 16: tests, then per flavour a signed APK and the Magisk module zip that carries it, both uploaded as artifacts, on the self-hosted runner. Builds are signed with the checked-in `android/app/debug.keystore` so any build can replace any other on the phone; a release key kept outside the repository is a prod concern (red-nose.md 15 and 19).

---

## 10. Observability

### 10.1 Logs

Container logs land in `/gateway/services/<service>` (one stream per instance, 30-day retention). Every API line is JSON with `requestId`, `service`, `env`, `node`, and the markers in api.md 16.

### 10.2 Metric filters (both environments)

| Filter name | Pattern | Metric (namespace `WMSFO/<env>`) |
|---|---|---|
| `live-put-failed` | `{ $.marker = "wmsfo_live_put_failed" }` | `LivePutFailed` |
| `publish-failed` | `{ $.marker = "wmsfo_publish_failed" }` | `PublishFailed` |
| `leader-lost` | `{ $.marker = "wmsfo_leader_lost" }` | `LeaderLost` |
| `leader-gained` | `{ $.marker = "wmsfo_leader_gained" }` | `LeaderGained` |
| `snapshot-write-failed` | `{ $.marker = "wmsfo_snapshot_write_failed" }` | `SnapshotWriteFailed` |
| `outbox-exhausted` | `{ $.marker = "wmsfo_outbox_exhausted" }` | `OutboxExhausted` |
| `alert-exhausted` | `{ $.marker = "wmsfo_alert_exhausted" }` | `AlertExhausted` |
| `health-unavailable` | `{ $.marker = "wmsfo_health_unavailable" }` | `HealthUnavailable` |
| `media-write-failed` | `{ $.marker = "wmsfo_media_write_failed" }` | `MediaWriteFailed` |
| `content-published` | `{ $.marker = "wmsfo_content_published" }` | `ContentPublished` |
| `live-tick` | `{ $.marker = "wmsfo_live_tick" }` (the leader's once-a-minute line while the event is live, api.md 16), value 1, default 0 | `EventLive` |
| `location-published` | `{ ($.outcome = "stored" \|\| $.outcome = "carried") && $.published is true }` (the `location accepted` line, api.md 16: a published fix the node stored or carried; a dropped fix is not published) | `LocationPublished` |
| `http-5xx` | `{ $.status >= 500 }` | `Http5xx` |

S3 request metrics on prefix `live/` (section 1.1) give `PutRequests` and `5xxErrors` for the live object; CloudFront's default metrics give requests, error rate, and cache hit ratio per distribution.

### 10.3 Alarms, all to `<alarm-topic>`

| Alarm | Condition | Meaning on event night |
|---|---|---|
| `wmsfo-no-location-while-live` | metric math: `EventLive` sum over 60 s at least 1 and `LocationPublished` sum over 60 s equal to 0, for 2 consecutive periods; missing data is not breaching; actions always on, in both environments (the dev copy is `wmsfo-dev-no-location-while-live`), so nobody enables or disables it | the helicopter phone stopped delivering |
| `wmsfo-live-put-failed` | `LivePutFailed` sum over 60 s at or above 5 | CDN is falling behind; check S3 and the instance role |
| `wmsfo-publish-failed` | `PublishFailed` sum over 60 s at or above 20 | hub delivery failing; site is on polling |
| `wmsfo-no-leader` | `LeaderGained` and `LeaderLost` pattern: `LeaderLost` in the last 60 s with no `LeaderGained` after it, evaluated as `LeaderGained` sum over 120 s is 0 while `LeaderLost` sum is at least 1 | alerts and outbox stalled |
| `wmsfo-health-unavailable` | `HealthUnavailable` sum over 60 s at or above 3 | database or migration trouble on a node |
| `wmsfo-http-5xx` | `Http5xx` sum over 60 s at or above 10 | look at the logs |
| `wmsfo-snapshot-write-failed` | any occurrence | admin writes failing on S3 |
| `wmsfo-s3-live-5xx` | S3 `5xxErrors` on filter `live` at or above 1 per minute | S3 itself |
| `wmsfo-cdn-error-rate` | CloudFront `5xxErrorRate` above 1 percent over 5 minutes | CDN or origin |

Every other prod alarm has a dev twin under the dev prefix `wmsfo-dev-` that watches the dev resources, except the two SES reputation alarms, whose metric is account-wide.

`<alarm-topic>` has `<inbox-address>` subscribed by email always and `<oncall-number>` by SMS during the event window (subscribed in the pre-event runbook, unsubscribed after).

### 10.4 Dashboards

One CloudWatch dashboard `wmsfo-<env>` with: `LocationPublished` per minute, `LivePutFailed` and `PublishFailed`, S3 `PutRequests` on `live/`, CloudFront requests and cache hit ratio, `Http5xx`, `LeaderGained` and `LeaderLost`, and the gateway fleet's instance count. The admin panel's dashboard is the operator's live view; CloudWatch is the after-the-fact view.

---

## 11. Runbooks

### 11.1 Pre-event (the week before)

1. Manual RDS snapshot.
2. Confirm SES production access and quota (section 5); send a test alert to a verified address from prod with a test event.
3. Confirm the prod secret's values and that both containers report healthy on `GET /api/health` through `<api-domain>`; confirm `POST https://<api-domain>/realtime/authorize` with an empty JSON body answers `404` with no body (the forwarded-header guard) and note whether the gateway refuses the path before it reaches the container.
4. Confirm `GET /admin/live` shows `lastWriteError` null and the CDN object matches (dashboard card green).
5. Scale the fleet: set the Auto Scaling group `<asg-name>` minimum and desired capacity to 10 (or more) large instances the day before, raising the maximum first if it is lower; confirm every instance runs both containers and the hub answers on each. The minimum matters: the group's target tracking policy scales an idle fleet back in within about six minutes when only the desired capacity (or only the maximum) is raised. Put the minimum back after the event.
6. Subscribe `<oncall-number>` to `<alarm-topic>`.
7. Beacons: create or rotate the helicopter beacon and the spare; enrol both phones; run the Red-Nose checklist on each; confirm heartbeats and telemetry on the beacons page; set the helicopter phone active.
8. Dry run against dev: dev event set live, Red-Nose replay of the 2025 route, preview site showing the tracker, alert email to a verified address.
9. Create the year's event in prod (inherits the latest route), set current, set scheduled with `scheduledAt`, `notify` as decided; check the site shows the countdown.

### 11.2 Event night

| Step | Who | Action |
|---|---|---|
| T-60 min | operator | Fleet scaled and healthy; beacons page shows both phones green; `POST /admin/live/republish` and confirm the dashboard card |
| T-10 min | operator | Message posted with `notify: false` unless the admin wants the email |
| T-0 | admin | `POST /admin/events/{id}/status { 3, notify }` from the panel; confirm the site switches to the tracker |
| flight | operator | Watch the beacons page and the dashboard card; on `lastWriteError`, Republish; on a stale helicopter phone, activate the spare |
| landing | admin | status 4 with `notify: false`; the leaderboard freezes |
| T+1 h | operator | Scale the fleet back to 2; unsubscribe the SMS number; manual RDS snapshot; export the event's locations (`GET /admin/events/{id}/locations` as CSV) to the team share |

### 11.3 Incident quick reference

| Symptom | Check | Action |
|---|---|---|
| Site shows the old status | dashboard card red | `POST /admin/live/republish`; if it stays red, `GET /admin/live` `lastWriteError` and the S3 metrics |
| No location on the site, phone green | `LocationPublished` metric; `isActive` on the beacons page | activate the right beacon; check the phone's `liveEventId` on its status screen |
| Phone red (heartbeat old) | telemetry age, battery, socket state | swap to the spare; the phone keeps retrying on its own |
| Alerts not arriving | `OutboxExhausted`, `AlertExhausted`, leader alarms | check SES quota and the leader; rows retry on their own up to 5 attempts |
| API 503 on one instance | `HealthUnavailable`, gateway instances view | the gateway keeps routing to that instance; `POST /mgmt/services/<service>/restart` or terminate the instance so the ASG replaces it |

---

## 12. Legacy migration tool

`tools/Wmsfo.Migrate` in the API solution, per contracts 10 and sql.md 15.

### 12.1 Inputs

```
AWS_REGION=<region> WMSFO_LEGACY_BUCKET=<legacy bucket> \
dotnet run -c Release --project tools/Wmsfo.Migrate -- \
  --legacy "<legacy connection string>" \
  --target "<WMSFO_DB_MIGRATION_CONNECTION value>" \
  --bucket "<bucket>" \
  --cdn-base-url "https://<cdn-domain>" \
  [--event-name-format "Santa Flyover {year}"] \
  [--dry-run]
```

Run from an operator machine with an AWS profile that can read the legacy bucket and write the new one, reachable to both databases (from a machine without the RDS certificate bundle the connection strings carry `Trust Server Certificate=true`). `--dry-run` reads everything, reports counts per step, writes nothing; because every step rolls back, the message, funds, and 2025 route steps report failures in a dry run (they cannot see the events the flight-history step rolled back), which the real run does not. Dev was migrated this way on 2026-09-12 (six ended events, 8,590 points, the 2025 recording, seven sponsors with logos, 31 messages, 45 contact messages, the linger setting at 30) after truncating the test data with `page`, `section`, `section_item`, `site_setting_draft`, `content_version`, `app_setting`, and content-referenced `media_asset` rows kept; the dev 2026 event and the year 2100 e2e walk event were created afterwards through the API.

### 12.2 Order and idempotency

The steps of sql.md 15 in order, each its own transaction on the new database, each idempotent by its natural key, each logging rows read, written, skipped. A rerun after a failure skips completed work. The tool reads the legacy bucket only for sponsor logo bytes (step 2) and writes them to the new bucket as media assets; it needs read on the legacy bucket and write on the new one.

### 12.3 Verification queries (printed at the end and checked by the operator)

| Check | Expectation |
|---|---|
| `select e.year, count(*) from location l join event e on e.id = l.event_id group by 1 order by 1` | matches `flight_history` counts per year |
| `select count(*) from event where status_id = 4` | 6 |
| `select count(*) from sponsor`, `sponsor_year` | 7, 25 |
| `select count(*) from event_message` | 31 minus skipped rows, listed |
| `select count(*) from contact_message` | 45 |
| `select data->'route'->>'routeId' from site_setting_draft where id = 1` | non-null, the 2025 route's id (the site route after the first publish); `GET <cdn>/routes/<sha256>.json` returns 200 with 1,065 points |
| `select key, value from app_setting` | `sponsor_linger_ms_per_dollar` = 30 |
| `select count(*) from media_asset where uploaded_by = 'migration' and state = 'ready'` | the number of legacy sponsors with a logo, minus any logged as failed validation; each has its object and variants under `media/{id}/` in the new bucket |
| `select count(*) from sponsor where logo_media_id is not null` | the same number |

### 12.4 Legacy sponsor logos

Each legacy full logo becomes a media asset in the new bucket (sql.md 15.10): the tool runs the API's confirm pipeline on the bytes, writes `media/{uuid}/{filename}` and the variants with the immutable header and no tag, and links the sponsor. Legacy small logos are not copied. The legacy bucket is left untouched and retired with the legacy stack.

### 12.5 What is not migrated

Everything in the retired list of sql.md 15.1. The legacy database is left untouched and kept for 90 days after cut-over, then dropped by the master user.

---

## 13. Cut-over

Dev first, then prod, same steps:

1. Rename the legacy API and site repositories to `<name>-legacy`; create `wmsfo-api`, `santa`, and `red-nose`; `wmsfo-admin-panel` keeps its repository and is migrated in place.
2. Create the Cognito pool and clients (section 4), the SES configuration set (section 5), the CloudFront settings (section 1.6), the IAM additions (6.1), the CI role (6.2).
3. Create the database and roles (section 2.2, sql.md 12); write the container secret (3.2).
4. From the gateway dashboard, upsert the manifest entry (3.1) with the first image tag CI produced; the upsert mints the publish token.
5. Deploy: the API boots, migrates, builds snapshot version 1, writes the live object. Verify `GET /api/health` on both hosts and `<cdn>/live/location.json`.
6. The legacy API is already stopped and its manifest entry deleted (the legacy site serves a static snapshot); the legacy database stays readable for the migration tool.
7. Run the migration tool (section 12); check the verification queries; `POST /admin/snapshot/rebuild`.
8. Set the Vercel env vars on the new site and admin projects; deploy; point `<site-domain>` and `<admin-domain>` at the new projects.
9. Create the new year's event (inherits the 2025 route), set current.
10. Leave the legacy bucket objects (the snapshot references the logo keys).

Rollback before step 8 is nothing: the static legacy site still runs. Rollback after step 8 is repointing the domains at the legacy Vercel projects; the new database is untouched by that.

---

## 14. Recovery

| Loss | Recovery |
|---|---|
| A node or instance | the ASG replaces it; the new node migrates (no-op), loads state, and serves |
| The live object | `POST /admin/live/republish` from the panel |
| The snapshot object | `POST /admin/snapshot/rebuild` |
| A route object | re-upload; the event's route row points at a key that no longer exists until then, and the site shows no route |
| A media object or variant | re-upload through the media library and re-select it where it was used (the old asset shows as a missing image until then); `GET /admin/media/{id}/usage` lists the places |
| The icon library objects | any node restart rewrites them when the library hash differs; to force it, clear `icon_library_state.library_sha256` |
| The database | restore the instance snapshot to a new instance, repoint `<db-host>` in the secret; every CDN object is a projection and is rebuilt by `rebuild` and `republish` |
| The bucket | the database is the truth for everything but media bytes; snapshot and live objects are rebuilt; the icon library is rewritten on the next boot; routes are re-uploaded from the team share (the exports in 11.2); media is re-uploaded from the originals the team keeps, which is why the media library's `title` field exists |
| The secret | recreate from the operator's copy; values are listed in 3.2 |

---

## 15. Cost (order of magnitude, per year)

| Item | Estimate |
|---|---|
| CloudFront, event night at 100k pollers | about $150 (contracts 1.7 pattern) |
| S3 requests and storage | under $5 |
| Tracker tiles on event night, 100k viewers on MapLibre | about $40 to $60 of CloudFront range requests (300 to 500 GB), against about $700 for the same viewers on Google dynamic map loads at $7 per thousand; the viewers who fall back to Google still cost that rate for their share |
| Map package storage | under 1 cent a month for the valley package; 10 to 20 cents a month for a corridor package with terrain, at about 2 cents per GB-month |
| Cognito | Essentials tier: free to 10,000 monthly active users, then about $0.015 per user per month; an event month with 20,000 active people is about $150. Lite is not in use. The person upsert's `AdminGetUser` (once per new `sub`) is an API call, not a billed user |
| SES | about $6 for 60,000 messages |
| Fleet scale-up, 10 large instances for a day | tens of dollars |
| RDS | already paid; the databases add nothing |
| Vercel | free tier for static projects |

---

## 16. Decisions made here

- Two database roles per environment, per sql.md 12 and 13.
- Admin TOTP is enforced by the API through `AdminGetUser` (`403 mfa_required`); the operator procedure in 4.3 is the complement, not the guarantee.
- Bucket object ownership enforced, ACLs off, Block Public Access fully on, read only by the distribution through origin access control.
- Origin Shield on; CORS for reads from a CloudFront response headers policy allowing `*`; one bucket CORS rule for the admin panel's presigned `PUT`; nothing from the viewer request in the cache key.
- Media lifecycle by object tag: `state=pending` expires after 1 day, `state=orphaned` after 7; nothing untagged expires. A third rule, `wmsfo-abort-multipart`, aborts incomplete multipart uploads after a day on every key (2026-10-08) and expires nothing.
- Cognito groups `admin`, `editor`, and `canvasser`; the API decides what each may do.
- The migration tool imports legacy logos as media assets rather than keeping legacy keys; the legacy bucket is retired.
- Price class North America and Europe.
- Cognito pool mail through Cognito's default sender; SES is used only by the API. A Custom Message Lambda gives the account emails the layout of the API's emails; a failure there falls back to Cognito's default message rather than blocking sign-up or sign-in (2026-09-27).
- One inline IAM policy `wmsfo-api` on the instance role for SES, `AdminGetUser` on the admin pool and the people pool, the people pool's `DescribeUserPool` and `UpdateUserPool` (the sign-ups switch), and its `AdminUserGlobalSignOut` and `AdminDeleteUser` (`WmsfoPeople`, the person delete); the existing broad S3 grant is left as is.
- The sign-up gate fails open on the block list and closed on dev's invitation list (2026-10-25). Both people pools run the gate, so a blocked address is refused before Cognito sends a verification email. A block secret that cannot be read lets the sign-up through: the block list only keeps out the few addresses an admin named, the API's first-sight check refuses them anyway (contracts 3.1), and a Secrets Manager or permission fault must not stop every sign-up on prod. Dev's invitation list keeps failing closed, because on dev it is the only thing that keeps outsiders out.
- One email address is one person (2026-10-25): the API calls `AdminGetUser` on the people pool only for a `sub` it has no row for, so the cost and the rate limit of that call scale with new sign-ups, not with requests; a deleted user's token answers `401 unknown_user` and never recreates the row (contracts 3.1).
- Deleting a person removes their sign-in (2026-10-25): the API signs the user out everywhere and deletes the Cognito user before it deletes the row, and deletes nothing when Cognito fails (contracts 4.5), so a person is never removed in the console by hand.
- The pools run on the Essentials tier (2026-10-25); Lite is not in use.
- The block list's secret is a copy (2026-10-25): `signup_block` is the truth and `<signup-block-secret>` holds it for the sign-up gate, so a sign-up never depends on the API answering. The API writes the secret after each committed block write, never inside the transaction, and a failed write never fails the request; the leader's 5 minute sync reconciles any difference (a failed write, a mirror run, a hand edit). One secret per environment, written through `WmsfoSignupBlocks` (6.1).
- CI pushes through an OIDC role; no access keys in GitHub.
- A second Vercel project per frontend with `dev` as its production branch, rather than relying on pull request previews (which are refused by every allow list).
- Alarms in both environments, the dev copies under the dev prefix; both have metric filters for the dashboard.
- The no-location alarm reads the event status through the `EventLive` metric (the API's `live tick` line) and is never toggled by hand (2026-10-22).
- The legacy database is kept 90 days after cut-over.
- The simulator beacon is a manifest service with its own secret and ECR repository, leader-gated through `/internal/leader` like the API's chores; the simulator's control page is a Vercel project signed in through a second client on the admin pool (2026-09-12). The simulator is a test beacon: never registered in prod, one fleet service against the dev API, one control page from `main` (2026-09-18). The prod to dev mirror keeps the dev `simulator` beacon row whole (`KEEP_DEV_BEACONS`), back under its stable id at or above 1000 (the hub presence identity is `<id>:<keyVersion>`, so the id must not move) and as dev's active beacon, so the service's key and hub session survive every run (2026-10-28, id rule 2026-10-29). The simulator has no database: its run lives in its beacon state document (contracts 9.5), and its old database and roles were dropped (2026-10-18).
- The legacy beacon left the fleet (2026-11-14): one systemd service on one host on the operator's network posts each polled fix to dev and prod as the beacon `legacy` in each, with a control page on the local network that sets the tracker's mode on request; its manifest entry `legacy-beacon-dev`, secret, ECR repository, and deploy workflow are gone.
- The people pool's hosted UI is unused: the site signs people in through the Cognito API (2026-09-12).

## 17. Needs a decision

Nothing open.

## 18. Operator to-do

- **Google Maps browser key.** The site and the admin panel share one key per environment (`VITE_GOOGLE_MAPS_KEY`); the panel uses it for the places map, the pin drag, and Places Autocomplete (admin.md 6.24). Each environment has its key: HTTP referrers limited to that environment's site and panel origins, APIs limited to Maps JavaScript and Places. Local runs on `http://localhost:5173` and `http://localhost:5174` are not in the dev key's referrers; add them when local map work needs them.
- **Simulator page on the prod admin pool.** The control page and the simulator's token check use the dev admin pool because the prod admin pool does not exist yet. When it does: create the `wmsfo-simulator` client on it (callback `https://<simulator-domain>/auth/callback`), set `VITE_COGNITO_AUTHORITY`, `VITE_COGNITO_DOMAIN`, and `VITE_COGNITO_CLIENT_ID` on the Vercel project to it and redeploy, set `SIM_COGNITO_ISSUER` and `SIM_COGNITO_CLIENT_IDS` in the simulator's secret to it, then delete the client on the dev pool.
- **SES daily quota.** Raise the account's daily sending quota above 100,000 before the event (section 5); it is 50,000.
- **CloudFront cache hit ratio.** The dashboard of 10.4 leaves the cache hit ratio out: CloudFront publishes it only with additional metrics switched on for the distribution, which is billed as custom metrics per distribution per month. Switch it on for prod before the event if the number is wanted, and add the widget then.
- **Tracker maps.** The glyph set is the one hand upload left (1.8); tile packages come through the tile CLI as `maps/{packageKey}/`. Both buckets hold the seeded valley archives and the glyphs under `basemap/`; every further package comes through `wmsfo-tiles upload` against the environment. `VITE_ROUTE_BASEMAP_URL` stays set on the two panel projects only (optional there, contracts 8.4) and is removed from the site projects.
- **Sign-up gate, dev.** In dev (sections 4.1, 5, 6.1, 6.2b, 9.1c), done once as the dev gate:
  1. Create `<allowlist-secret>` in Secrets Manager with the first list as its string, a JSON array such as `["you@<mail-domain>", "*@<mail-domain>"]`.
  2. Create the function's execution role with `AWSLambdaBasicExecutionRole` and the dev inline policy of 6.2b.
  3. Create `<signup-gate-function>` (`wmsfo-dev-gate`, Node.js 22, `index.handler`, 128 MB, 10 s) from a zip of `lambdas/signup-gate/`, with its dev environment variables of 6.2b.
  4. Invoke it once with `{"action":"sync-ses"}` and check the log line and that `wmsfo-api` on `<instance-role>` now holds `SesSendProd` and `SesSendDevAllowList` in place of the unnamed SES statement.
  5. Add the resource-based permission for `cognito-idp.amazonaws.com` scoped to the dev people pool's ARN, and set the function as the Pre sign-up trigger of `wmsfo-dev`. Try a sign-up with an address outside the list and see the refusal.
  6. Create the EventBridge schedule `rate(5 minutes)` targeting the function with the input `{"action":"sync-ses"}`.
  7. Grant the CI role `lambda:UpdateFunctionCode` and `lambda:GetFunctionConfiguration` on the function, and set the `dev` environment secret `SIGNUP_GATE_FUNCTION` to its name.
  8. For the block list (2026-10-25): add the dev `<signup-block-secret>` to the role's `GetSecretValue` statement as in 6.2b, add the environment variable `BLOCKLIST_SECRET_ID` naming it (`aws lambda update-function-configuration` replaces the whole variable set, so pass all six), set `SIGNUP_GATE_FUNCTION` on the `dev` environment and delete the old `DEV_GATE_FUNCTION` secret. Block an address in the dev panel, wait for the secret to change, and try a sign-up with it: "This address cannot sign up here.", and no email arrives.
- **Sign-up gate, prod.** In prod (sections 4.1, 6.2b, 9.1c, 16), after the API that writes `<signup-block-secret-prod>` is deployed:
  1. Create `<signup-block-secret-prod>` holding `[]` if it does not exist yet (3.2); the API's leader fills it within 5 minutes.
  2. Create the function's execution role, trusted by `lambda.amazonaws.com`, with `AWSLambdaBasicExecutionRole` and the prod inline policy of 6.2b (only `GetSecretValue` on `<signup-block-secret-prod>`).
  3. Create `<signup-gate-function>` (`wmsfo-signup-gate-prod`, Node.js 22, `index.handler`, 128 MB, 10 s) from a zip of `lambdas/signup-gate/` (`index.mjs` and `package.json`, as the workflow builds it), with the one environment variable `BLOCKLIST_SECRET_ID` naming `<signup-block-secret-prod>`. No `ALLOWLIST_SECRET_ID`, no SES variables, no schedule.
  4. Add the resource-based permission: `aws lambda add-permission --function-name <signup-gate-function> --statement-id cognito-prod-people --action lambda:InvokeFunction --principal cognito-idp.amazonaws.com --source-arn arn:aws:cognito-idp:<region>:<account-id>:userpool/<pool-id>` with the prod people pool's id.
  5. Set the trigger. `UpdateUserPool` resets every setting it is not given, so read the pool with `aws cognito-idp describe-user-pool`, take the full set of updatable settings from it (among them `Policies`, `DeletionProtection`, `LambdaConfig` with the existing `CustomMessage`, `AutoVerifiedAttributes`, `VerificationMessageTemplate`, `MfaConfiguration`, `EmailConfiguration`, `AdminCreateUserConfig`, `UserAttributeUpdateSettings`, `AccountRecoverySetting`, `UserPoolTier`), add `PreSignUp` naming the function's ARN to `LambdaConfig`, and replay the whole set through `aws cognito-idp update-user-pool`. Describe the pool again and compare: only `LambdaConfig.PreSignUp` differs, and `AdminCreateUserConfig.AllowAdminCreateUserOnly` still matches the `sign_ups_open` setting.
  6. Grant the CI role `lambda:UpdateFunctionCode` and `lambda:GetFunctionConfiguration` on the function, and set the `prod` environment secret `SIGNUP_GATE_FUNCTION` to its name.
  7. Check: a sign-up with a blocked address answers "This address cannot sign up here." and sends no email; a sign-up with any other address receives its code; the function's log shows one `signup_gate` line per try and no `"check":"blocks"` line.
- **Cut-over mail cleanup.** Remove the unused wmsfo-cognito-dev identity policy on the personal domain identity; the legacy PHP mail relay and its contact address on the old flyover domain retire with the legacy stack.
