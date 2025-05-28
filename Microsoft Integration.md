# Microsoft Integration

## Why Setup an Organization?

So we can use the Teams Graph API.

[The Teams Graph API is a metered API](https://learn.microsoft.com/en-us/graph/metered-api-overview), which means that it will have limits in price and calls.

To access metered APIs and services in Microsoft Graph, an application must be associated with an active Microsoft Azure subscription.

Metered APIs are billed according to API usage.

### Fetching Transcription and Recording

[Main documentation page](https://learn.microsoft.com/en-us/microsoftteams/platform/graph-api/meeting-transcripts/overview-transcripts)

To fetch the transcript and recording for a particular meeting:

- Configure permissions on Microsoft Entra ID to access transcript and recording
- Get notified when the meeting transcripts and recordings are available
- Use Graph APIs to fetch transcript
- Use Graph APIs to fetch recording

### Permissions

Either:

- Organization-wide across the whole tenant. [More info](https://learn.microsoft.com/en-us/graph/permissions-reference#online-meetings-permissions).
- Meeting-specific resource-specific consent permissions. Authorized users can install your app in the meeting chat. [More info](https://learn.microsoft.com/en-us/microsoftteams/platform/graph-api/rsc/resource-specific-consent#rsc-permissions-for-a-chat-or-meeting).

### Notifications

- Subscribe to a meeting to receive a notification when a change related with transcripts and recordings occur—when they become available. [More info](https://learn.microsoft.com/en-us/graph/teams-changenotifications-callrecording-and-calltranscript).
- Transcript: .vtt file
- Recording: .mp4 file

Types of changes:

- Tenant level (organization / user)
- Meeting level
- User level
- App-scoped (meetings that have provided RSC to the app)

### Get info

[Transcript](https://learn.microsoft.com/en-us/graph/api/resources/calltranscript?view=graph-rest-1.0&toc=/microsoftteams/platform/toc.json&bc=/microsoftteams/platform/breadcrumb/toc.json)
[Recording](https://learn.microsoft.com/en-us/graph/api/resources/callrecording?toc=/microsoftteams/platform/toc.json&bc=/microsoftteams/platform/breadcrumb/toc.json&view=graph-rest-1.0)

## Getting started with Microsoft 360

It's a singular API to get access to all of Microsoft 365 products. To use it we should register an app and get auth tokens for the service we need. Quick start.

### Creating Organization

Steps taken to create our Callsight Organization:

1. Buy domain callsight.tech from Hostinger.
2. Create a CloudFlare Dashboard account and add the domain. Complete overview instructions by adding CloudFlare's name servers into the Hostinger config. This is like changing where the domain points to.
3. Create a free Zoho Email account to get 5 free email accounts and to able to send emails from them. Set it up automatically using a CNAME auth provided by Zoho. Create all users. Add DNS Mapping automatically provided by Zoho. Test the email.
4. [Create a Microsoft organizational account](https://www.youtube.com/watch?v=4gTW9_-qjjM). Use a phone number not used in any other Microsoft account. Can't go forward with the process.
5. After weeks of wait, phone number worked:
   - Phone number: +52 4461317653
   - Email: fer@callsight25.onmicrosoft.com
   - Password: +\*\*\*\*\*\*\*\*@callsight
   - Tenant ID: 25edc74d-6ecf-4a26-ad86-fb3019a81dae
6. To use the domain with Vercel and Render's production servers, check their documentation. We'll need to add records into Cloudflare where necessary.

### Setting up Domain and Email

1. Log In to [Microsoft Organization Management Portal](https://support.microsoft.com/en-us/account-billing/manage-organizations-for-a-work-or-school-account-in-the-my-account-portal-a9b65a70-fec5-4a1a-8e00-09f99ebdea17), and into the Admin Center.
2. Select "Use your existing email and custom domain with Teams". Follow instructions. This will also change DNS records from Zoho to Microsoft. Setup Microsoft 2FA.
   - New Email: fer@callsight.tech
3. Go to the [Microsoft 365 plans and pricing page](https://www.microsoft.com/en-us/microsoft-365/business#xda161228192246d09ec6f6ef8b1af87e) and select Basic Trial, with no renew.
   - Subscription ID: 791de7b2-5ae5-4bf8-c23e-4e68c68f246b
4. Now, we can Sign In with our email with custom domain and access Teams and Outlook (wait for it to activate).

## Register an App project

Ideally, one would generate a Developer Tenant ID in the [Join the Microsoft 365 Developer Program](https://developer.microsoft.com/en-US/microsoft-365/dev-program) page. This would be necessary so we don't use our Production Tenant for development. We can dismiss this step.

1. Go to [Use the Microsoft Graph API](https://learn.microsoft.com/en-us/graph/use-the-api) to learn the overall process of using the API.
2. Follow [steps for registering an app in Entra Admin Center](https://learn.microsoft.com/en-us/graph/auth-register-app-v2). Set support for Accounts in any organization directory.
   - Name: Callsight
   - Application ID: 51ac005f-dd72-4740-90c8-6856c223ec77
   - Object ID: 823cda3f-0d3a-42b7-844c-d405af39704d
3. Following the same instructions, configure a URI accepted destinations after a user signs in. This means that this list of URI's are allowed to obtain the sign in tokens. Add the URIs and select only Access Tokens. [More info on OAuth2.0 grant flow](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-implicit-grant-flow?WT.mc_id=Portal-Microsoft_AAD_RegisteredApps). [More info on redirect URIs](https://learn.microsoft.com/en-us/entra/identity-platform/reply-url). Good practice would be a designated route, like `/auth-response`, but this is good for now.
   - https://callsight.tech
   - https://staging.callsight.tech
   - http://localhost:3000
1. Optionally, update Branding & properties for App, such as name, logo, url, etc.

In order to get developing, the following reads are recommended:

- [Understanding Authorization with Microsoft](https://learn.microsoft.com/en-us/graph/auth/auth-concepts)
- [Get Access in behalf of a user](https://learn.microsoft.com/en-us/graph/auth-v2-user?tabs=http)
- [Quickstart Sample](https://developer.microsoft.com/en-us/graph/quick-start). Doesn't use MSAL but it's still good to check out.

## Overview of Microsoft Graph API Auth

[Documentation](https://learn.microsoft.com/en-us/graph/auth/)

Core parameters to use when registering a new application in Microsoft Entra Admin Center:

- App ID: Identifier assigned by Microsoft Identity Platform
- Redirect URI/URL: Endpoints specifically intended to receive responses from MIP. Should be specific endpoints, no wildcard, no parent. Just the exact URL.
- Credential (password): Upload a certificate (public key) for verification with MIP. Only used when an app has a server-side where it can securely store an access token (private key). This way, Microsoft verifies our message's signature.

Any "accessing in behalf of the user" has two factors:

1. App's delegated permissions (scopes): Granted by a signed in user.
2. User's permissions: Have enough permissions to access the resource, owner or roles.

[Library of granular permissions](https://learn.microsoft.com/en-us/graph/permissions-reference)

Access tokens are provided by the Microsoft Identity Platform. They are JWT tokens. To manage them, it is recommended to use the Microsoft Authentication Library. For example, for Node.js.

Microsoft's auth code flows follows the [OAuth 2.0 authorization code grant flow](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-auth-code-flow). We can avoid running it manually by using the MSAL library.

[Step by step](https://learn.microsoft.com/en-us/graph/auth-v2-user?tabs=http#step-1-request-authorization)

1. Use signed-in user to get permissions and code
2. Use code and permissions to get access and refresh token
3. Use access token to authenticate with Microsoft Graph API
4. Use refresh token to renew access token

- I should use `common` tenant value to ensure compatibility with all MS account types.
- Redirect URI provided must match one that's been configured when registering app.
- `scope=offline_access` is used to obtain a refresh token.
- [Overview of permissions that can be granted](https://learn.microsoft.com/en-us/graph/permissions-overview?tabs=http)

[Best practices for using Microsoft Teams Graph API](https://learn.microsoft.com/en-us/graph/best-practices-graph-permission)

## Getting started with MSAL's Python SDK

[Documentation](https://learn.microsoft.com/en-us/entra/msal/python/)

[Permissions required to access Recordings and Transcripts APIs](https://www.youtube.com/watch?v=YHVMERrV8Hw)

