# Before you Begin

Before you install and set up haaska, there are some things you should set up and have ready. Without these, Amazon's Alexa Voice service and haaska will not work.

## Version

You must be running [Home Assistant 0.78](https://www.home-assistant.io/blog/2018/09/17/release-78/) or [newer](https://www.home-assistant.io/latest-release-notes/). Older versions are no longer compatible with this latest release.

## Port Forwarding

You must have port forwarding set up for the Network were you have Home Assistant running. The port forwarding will have to be a forwarding fo type ssh. The destination port can be the default one **22** fot the SSH protocol, or another one that you chose.

## Dynamic DNS

If your connection/Home Assistant install doesn't have a static IP to the internet (most installs won't), then you'll need to use a Dynamic DNS service.

There are several Dynamic DNS services out there, like DuckDNS, or no-ip.

If do do not have one, we recommend Duck DNS that integrates with Home Assistant: [HomeAssistant DuckDNS Integration](https://www.home-assistant.io/integrations/duckdns/)

## Amazon Developer and AWS Account

You will need to have a valid Amazon Developer, and AWS account. These are free to sign up for.

For [Amazon Developer](https://developer.amazon.com), go to their page ([developer.amazon.com](https://developer.amazon.com)), and click "Sign In". From there, you can click "Create your Amazon Developer account".

**NOTE:** The developer account must be created with the same email address you have on the Alexa Device

For [Amazon Web Services (AWS)](https://aws.amazon.com), go to their page ([aws.amazon.com](https://aws.amazon.com)), and click "Sign Up". It will ask you for a credit card, but do not worry - AWS includes a "free tier". The service that haaska uses, AWS Lambda, will allow up to 1,000,000 requests, per month, free. You can read more here: [AWS Lambda - Pricing](https://aws.amazon.com/lambda/pricing/).

**NOTE:** The AWS Account can be with a different email.

**For your own safety, you are encouraged to look at [Billing](https://console.aws.amazon.com/billing/home), and set limits/budgets, just in case. If you use other AWS Services, they may be subject to a cost.**

## Docker to perform Build

If you are building your own Lambda (haaska sshtunnel version) you need to have Docker running

---

## Next Step

Now let's go to [Downloading and Preparing for haaska](Downloading-and-Preparing-haaska)
