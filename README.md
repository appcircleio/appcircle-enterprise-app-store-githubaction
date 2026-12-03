## Appcircle Enterprise App Store

Appcircle Enterprise App Store is your own mobile app store for providing access
to in-house apps with a customizable mobile storefront.

- **Customizable Storefront:** Distribute your in-house apps with a fully
  customizable mobile storefront.
- **Secure Distribution:** Everything you need for secure, streamlined
  distribution of your in-house apps.
- **No MDM Required:** Allows distribution of B2B and B2E applications without
  the need for an MDM solution and enrollment.

Learn more about
[Appcircle Enterprise App Store](https://appcircle.io/enterprise-app-store?utm_source=github&utm_medium=plugin&utm_campaign=enterprise_app_store).

## What Sets Apart Appcircle Enterprise App Store

1. **Direct File Sharing:**
   - **Skip Traditional Stores:** Distribute iOS (.ipa) and Android (.apk)
     binaries directly, avoiding the need to wait for Apple App Store or Google
     Play approvals. Android App Bundles (.aab) can be uploaded, but they are
     for Google Play submission only and cannot be published to the Beta or Live
     channel.
2. **Flexible Sharing Options:**
   - **Beta and Live Channels:** Share your app on the Beta channel for testing
     new features or identifying bugs, or on the Live channel for stable
     versions.
   - **Unlisted Publishing:** Publish an app version as unlisted to make it
     accessible only through a direct link, without appearing in the store's app
     list.
3. **Enhanced Security:**
   - **Secure Authentication:** Access the Enterprise App Store with extra
     secure authentication using Enterprise Authentication Methods.
   - **Controlled Access:** Ensure that only authorized users can access the app
     store and its contents.
4. **Customizable Mobile Storefront:**
   - **Tailored Experience:** Provide a customizable mobile storefront for your
     in-house apps, ensuring a tailored experience that aligns with your brand
     and user needs.
5. **No MDM Requirement:**
   - **Simplified Distribution:** Distribute B2B and B2E applications without
     the need for a Mobile Device Management (MDM) solution or enrollment,
     reducing complexity and costs.
6. **Streamlined Workflow:**
   - **Seamless Integration:** Integrates smoothly with your existing workflow,
     making it easy to manage and distribute apps within your organization.
   - **Efficient Management:** Track and manage applications, versions, testers,
     and teams effectively, ensuring a smooth distribution process.
7. **Re-sign and Auto Re-sign:**
   - **Update Without Rebuilding:** Re-sign iOS and Android binaries with
     updated signing identities, manually or automatically, and keep
     distributing without a new build.

These features make the Appcircle Enterprise App Store a powerful tool for
securely and efficiently distributing in-house applications, offering
flexibility, enhanced security, and a streamlined workflow.

### System Requirements

**Compatible Agents:**

- macos-14 (arm64)
- Ubuntu-22.04

Note: Both Appcircle Cloud and self-hosted Appcircle installations are
supported. See [Self-Hosted Appcircle](#self-hosted-appcircle) below to
configure custom endpoints.

![Enterprise App Store Dashboard](images/ent_app_store.png)

### Generating/Managing the Personal API Tokens

To generate a Personal API Token:

1. In the left sidebar, go to **Organization** > **Security**.
2. Find the **Personal access key** section.
3. Select **Generate key** to generate your token.

![Token Generation](images/PAT.png)

## How to use Appcircle Enterprise App Store Action

Replace `<version>` with a release tag from the
[Releases](https://github.com/appcircleio/appcircle-enterprise-app-store-githubaction/releases)
page. A tag can be moved to another commit; to use an immutable reference, pin
the full-length commit SHA of that release instead, for example
`@<commit-sha> # <version>`.

```yml
- name: Publish App to Appcircle Enterprise App Store
  id: store-publish-to-appcircle
  uses: appcircleio/appcircle-enterprise-app-store-githubaction@<version>
  with:
    personalAPIToken: ${{ secrets.AC_PERSONAL_API_TOKEN }}
    appPath: APP_PATH
    summary: SUMMARY
    releaseNotes: RELEASE_NOTES
    publishType: PUBLISH_TYPE # "0": None, "1": Beta, "2": Live
```

- `personalAPIToken`: The Appcircle Personal API token is utilized to
  authenticate and secure access to Appcircle services, ensuring that only
  authorized users can perform actions within the platform.
- `appPath`: Indicates the file path to the application that will be uploaded to
  the Appcircle Enterprise App Store.
- `releaseNote`: Contains the details of changes, updates, and improvements made
  in the current version of the app being published.
- `Summary`: Used to provide a brief overview of the version of the app that is
  about to be published.
- `publishType`: Specifies the publishing status as either none, beta, or live,
  and must be assigned the values "0", "1", or "2" accordingly.

### Sub-Organizations

If your Personal API Token belongs to the root organization but the target
Enterprise App Store profile lives in a sub-organization, set the optional
`subOrganizationName` input. The action re-authenticates the same token against
that sub-organization and runs every subsequent call there, so the upload and
publish land in the sub-organization instead of the root organization.

```yml
- name: Publish App to Appcircle Enterprise App Store
  uses: appcircleio/appcircle-enterprise-app-store-githubaction@<version>
  with:
    personalAPIToken: ${{ secrets.AC_PERSONAL_API_TOKEN }}
    subOrganizationName: YOUR_SUB_ORGANIZATION_NAME
    appPath: APP_PATH
    summary: SUMMARY
    releaseNotes: RELEASE_NOTES
    publishType: PUBLISH_TYPE # "0": None, "1": Beta, "2": Live
```

- `subOrganizationName`: Name of the sub-organization to upload into. Optional;
  defaults to the root organization. The name must match exactly and the token
  must have access to that sub-organization, otherwise the action fails instead
  of falling back to the root organization. It works the same way against a
  self-hosted installation; combine it with the `authEndpoint` and `apiEndpoint`
  inputs described below.

### Self-Hosted Appcircle

If you run a self-hosted Appcircle installation, point the action to your own
servers with the optional `authEndpoint` and `apiEndpoint` inputs. When omitted,
they default to the Appcircle cloud (`https://auth.appcircle.io` and
`https://api.appcircle.io`), so existing cloud workflows keep working without
any change.

```yml
- name: Publish App to Appcircle Enterprise App Store
  uses: appcircleio/appcircle-enterprise-app-store-githubaction@<version>
  with:
    personalAPIToken: ${{ secrets.AC_PERSONAL_API_TOKEN }}
    appPath: APP_PATH
    summary: SUMMARY
    releaseNotes: RELEASE_NOTES
    publishType: PUBLISH_TYPE # "0": None, "1": Beta, "2": Live
    authEndpoint: https://auth.your-appcircle-domain.com
    apiEndpoint: https://api.your-appcircle-domain.com
```

- `authEndpoint`: Base URL of the self-hosted Appcircle authentication server.
  Optional; defaults to `https://auth.appcircle.io`.
- `apiEndpoint`: Base URL of the self-hosted Appcircle API server. Optional;
  defaults to `https://api.appcircle.io`.
- Set `authEndpoint` and `apiEndpoint` together. If you set only one of them,
  the step stops before it sends a request, so a self-hosted token never goes to
  the Appcircle cloud.

> **Self-signed or private CA certificates:** If your self-hosted Appcircle
> server uses a self-signed certificate (or one issued by a private/internal
> CA), requests will fail certificate validation. The action does not disable
> TLS verification. Trust the server's CA on the runner: set the
> `NODE_EXTRA_CA_CERTS` environment variable to a PEM file containing the CA
> certificate, or add the CA to the system certificate store.

### Leveraging Environment Variables

Utilize environment variables seamlessly by substituting the parameters with
`${{ env.VARIABLE_NAME }}` in your workflow inputs. The action automatically
retrieves values from the specified environment variables within your pipeline.

**Ensure that this action is added after build steps have been completed.**

**If two workflows start simultaneously, the last workflow to reach the publish
step will be the up-to-date version on the Enterprise App Store. If these
workflows building the same package version, the first publish will be
successful, while later deployments with the same version will fail.**

If you would like to learn more about this action and how to utilize it in your
projects, please
[contact us](https://appcircle.io/contact?utm_source=github&utm_medium=plugin&utm_campaign=enterprise_app_store)

### Reference

For more detailed instructions and support, visit the
[Appcircle Enterprise App Store documentation](https://docs.appcircle.io/marketplace/github-marketplace/enterprise-app-store?utm_source=github&utm_medium=plugin&utm_campaign=enterprise_app_store).
