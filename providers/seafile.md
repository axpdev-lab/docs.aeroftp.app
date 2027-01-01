# Seafile

<ProviderPlanCard id="seafile" />

Seafile is an open-source file platform commonly deployed as a self-hosted service, but AeroFTP's preset also works with managed hosted instances such as Seafile Plus / Seafile Cloud when they expose SeafDAV.

## Connection Settings

| Field | Value | Notes |
|-------|-------|-------|
| Protocol | WebDAV | Built-in preset |
| Endpoint URL | `https://plus.seafile.com/seafdav/` | Filled in by default. For your own server, `https://your-server.com/seafdav/`; see the steps below |
| Port | 443 | HTTPS |
| Username | Your Seafile email | |
| Password | Your Seafile password | |

## How to Connect

1. Open AeroFTP.
2. Open the **Add Service** tab and choose **Seafile**.
3. Enter your Seafile email in **Username** and your password in **Password**.
4. Only for your own server: open **Advanced**, click **Edit**, then **Edit anyway**, and replace the **Endpoint URL** with your address, for example `https://your-server.com/seafdav/`.
5. Click **Save**, then connect from the new card in **My Servers**.

## Features

- **File operations**: Upload, download, rename, move, and delete files and folders.
- **Deployment flexibility**: Connect to self-hosted Seafile servers or hosted Seafile services through the same SeafDAV endpoint pattern.
- **AeroSync**: Supported with size + modification time compare mode.

## Hosted Seafile Plus: Observed Trial Behavior

The commercial model for **Seafile Plus** is less transparent on the public site than on the logged-in account pages. Based on a current hosted account verification on 2026-05-13:

- the organization billing page showed **Team Plan Trial**
- the hosted trial exposed **up to 3 users**
- the organization storage line showed **1 GB total**
- the organization dashboard showed **300 GB monthly traffic**
- the organization dashboard showed **6 AI credits per month**
- the billing page showed **USD 0** with a 30-day window and a next billing date one month later

This clarifies the distinction between plan data and tenant configuration:

- the **organization-level hosted trial** is the part that belongs in pricing docs (`1 GB total`, `3 users`, `300 GB monthly traffic`, `6 AI credits/month`)
- the **user quota** is assigned by the org admin and can be changed at any time, so it should not be documented as a public Seafile plan limit

The reminder email sent by Seafile Plus says the team has been deactivated and can be reactivated by clicking the recovery link. The public pricing text also describes the cloud offer as a **trial plan** that is inactivated after 30 days and deleted within a retention window. In the observed account, the deactivation email could still be used to reactivate the trial month-by-month. That behavior is useful for testing, but it should be treated as an **observed account state**, not as a guaranteed public policy.

## Tips

- The WebDAV endpoint path is `/seafdav/` - make sure to include the trailing slash.
- On a self-hosted server, WebDAV is off by default and the administrator has to turn it on, then restart Seafile. Hosted Seafile services usually manage this for you. The setting depends on the server version:
  - Seafile 14.0 and later: `ENABLE_SEAFDAV=true` in the `.env` file
  - Seafile 13.0 and earlier: `enabled = true` in the `[WEBDAV]` section of `seafdav.conf`
- On a server installed from the binary packages without a proxy for WebDAV, the address needs port 8080, as in `your-server.com:8080/seafdav/`.
- Seafile libraries appear as top-level directories in the WebDAV view.
- If you are documenting **Seafile Plus**, use the **organization plan / billing pages** for plan limits and treat user quotas as admin configuration.
- Hosted trial retention wording appears inconsistent between surfaces: account emails may mention deletion after 60 days, while other Seafile trial wording references deletion within 90 days. Verify the current wording in the active account before documenting retention behavior.
- Hosted trial reactivation currently appears to work through reminder-email links, but it is safer to document this as an observed behavior, not a guaranteed renewable free plan.

## Related Documentation

- [WebDAV](/protocols/webdav)
- [Seafile manual: WebDAV extension](https://manual.seafile.com/latest/extension/webdav/)
