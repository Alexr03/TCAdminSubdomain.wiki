# CloudFlare

## Setup

You first need a CloudFlare account with your domains connected. This wiki will not cover this and you are expected to have at least some basic knowledge on how CloudFlare works!

Follow this tutorial by CloudFlare themselves: [Click Here](https://support.cloudflare.com/hc/en-us/articles/201720164-Creating-a-Cloudflare-account-and-adding-a-website)

***

## Generating an API Key
[Source](https://support.cloudflare.com/hc/en-us/articles/200167836-Managing-API-Tokens-and-Keys)

To generate an API token:

1. Log in to the Cloudflare dashboard.
2. Under the My Profile dropdown, click My Profile.
3. Click the API tokens tab.
4. Click the Create Token button. You will see the Create Token screen.

![](https://images.ctfassets.net/slt3lc6tev37/3ijFOkpuL26m3DiYIcPjDt/8408feddf680ce253c8e5dbdfcd2f8fb/api_tokens.png)

5. Click "**Custom token**" at the bottom of the list.
6. Give the Token a descriptive name
7. Allow the token these permissions:
* Zone | Zone | Read
* Zone | DNS | Edit
8. **(Optional)** Setup IP Filtering
9. Click "**Continue to summary**" to create the API key.

![](https://images.ctfassets.net/slt3lc6tev37/2ruzBFD4605ihjerLiDgel/446fefd006b89bcd1f5fb3ad5a7651ae/api_token_screenshot.png)

10. Once generated, copy this key and input it into the CloudFlare configuration page on TCAdmin.


***

## Allow specific domains

Once you have entered your API key. You need to refresh the page (so the domain boxes update) so you can allow the specific domains on your account to be used by users.

For each domain you wish to allow to be used, move it from the left box into the right box.
Once you are satisfied, save the configuration. And CloudFlare is now all setup!