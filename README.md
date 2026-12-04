# Free Proxy List
[![Free Proxies](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/banners/4-free-proxy-list.png)](https://oxylabs.io/products/free-proxies?utm_source=github&utm_medium=referral&utm_content=free-proxy-list&utm_campaign=banner&groupid=877)

<a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=free-proxy-list&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/🚀_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
<a href="https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=free-proxy-list&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📚_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
<a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=free-proxy-list&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📊_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
<a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/💬_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
<a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/▶️_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>

Oxylabs [proxy servers](https://oxylabs.io/products/free-proxies?utm_source=github&utm_medium=referral&utm_content=free-proxy-list&groupid=877) with HTTP(S) and SOCKS5 support, managed from the [dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=free-proxy-list&groupid=877):

- [x] HTTP/HTTPS/SOCKS5 proxies
- [X] Residential, datacenter, ISP and mobile proxies
- [X] IPs across 195 countries, with city and state-level targeting
- [X] Exceptional performance & speed

- [What is a free proxy list?](#what-is-a-free-proxy-list)
- [How to get free proxy server IPs](#-how-to-get-free-proxy-server-ips)
- [Easy proxy management on Chrome](#-easy-proxy-management-on-chrome)
- [Simple integration](#-simple-integration)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is a free proxy list?

A proxy list is a set of IP addresses and ports you can route your requests through, so the target
site sees the proxy's address instead of yours. Most lists published as "free proxy lists" are
scraped from open proxies run by strangers: they are slow, usually already blocked, often offline
within hours, and anything you send through them is readable by whoever runs the server.

The proxies here are different in one respect that matters: they are **Oxylabs proxies from the same
pool paying customers use**, issued to your own account with your own credentials. Residential,
datacenter, ISP and mobile proxies all run through the same integration, so what you build while
evaluating is what you keep.

## 🛠️ How to get free proxy server IPs

1. Register an account on the [Oxylabs dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=free-proxy-list&groupid=877).
2. Head to the [Datacenter Proxies page](https://dashboard.oxylabs.io/en/overview/datacenter-proxies?utm_source=github&utm_medium=referral&utm_content=free-proxy-list&groupid=877) and create a proxy user.
3. Test the connection using a proxy manager or send a web request via cURL, Python, or your preferred setup.

![](images/free_proxies.png)


## 🧩 Easy proxy management on Chrome

[Oxy® Proxy Manager](https://oxylabs.io/products/chrome-proxy-extension?utm_source=github&utm_medium=referral&utm_content=free-proxy-list&groupid=877) is a **free Chrome extension** enabling you to easily switch between multiple IP addresses during browsing sessions. See the [integration steps](https://developers.oxylabs.io/integrations/proxy-integrations/oxy-proxy-extension-for-chrome?utm_source=github&utm_medium=referral&utm_content=free-proxy-list&groupid=877) to find out more.

![](images/oxy_proxy.png)

## 🔗 Simple integration

Oxylabs' free premium proxies easily integrate with various third-party tools and enhance their functionality. Explore detailed [integration guides](https://oxylabs.io/resources/integrations?utm_source=github&utm_medium=referral&utm_content=free-proxy-list&groupid=877) and  [documentation](https://developers.oxylabs.io/products/proxies/datacenter-proxies?utm_source=github&utm_medium=referral&utm_content=free-proxy-list&groupid=877).

[![cURL](https://img.shields.io/badge/cURL-073551?style=for-the-badge&logo=curl&logoColor=white)](https://curl.se) [![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org) [![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript) [![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://php.net) [![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)](https://go.dev) [![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://www.java.com) [![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=c-sharp&logoColor=white)](https://dotnet.microsoft.com/languages/csharp)

### Python integration example

Install the [requests](https://requests.readthedocs.io/en/latest/) library using `pip` via your terminal:

```bash
pip install requests
```

Then, create a new Python file and utilize this code sample: 

```python
import requests

# Replace with your proxy user credentials.
username = 'USERNAME'
password = 'PASSWORD'

# Port `8000` rotates IPs from your proxy list.
address = 'dc.oxylabs.io:8000'

proxies = {
   'https': f'https://user-{username}:{password}@{address}'
}

response = requests.get('https://ip.oxylabs.io/location', proxies=proxies)

print(response.text)
```

## Practical use cases

| Use case | How the free proxies fit |
| --- | --- |
| Testing a proxy integration | Confirm your code, headers and authentication work before buying a plan |
| Small scraping jobs | A short run needs nothing beyond one proxy user and a few lines of code |
| Checking geo-restricted content | See what a page looks like from an IP in another country |
| Ad and SERP verification | Check how a listing or ad renders from outside your own network |
| Benchmarking providers | Measure real success rates and latency rather than reading a comparison table |
| Browsing with a quick IP switch | Use the Chrome extension to change address without touching your setup |

## Why choose Oxylabs?

- **Real infrastructure, not a scraped list:** the same datacenter pool paying customers use, issued to your own account.
- **Private credentials:** your traffic goes through a proxy only you can authenticate to, not an open relay.
- **Grows with the job:** move to residential or a larger datacenter plan without changing your integration.
- **Easy switching:** the free Oxy Proxy Manager Chrome extension changes IP without touching your setup.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=free-proxy-list&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### How are these different from public free proxy lists?

Public lists are open proxies run by unknown operators — slow, frequently offline, usually already
blocked, and unsafe for anything sensitive. These are Oxylabs datacenter proxies issued to your
account, with credentials only you hold.

### Are free proxies safe to use?

Proxies from an unknown operator are not: whoever runs the server can see and alter unencrypted
traffic. Proxies tied to your own account with your own credentials do not have that problem.

### What are the limits?

Datacenter proxies billed per IP follow the [fair usage policy](https://developers.oxylabs.io/products/proxies/datacenter-proxies/fair-usage-policy?utm_source=github&utm_medium=referral&utm_content=free-proxy-list&groupid=877):
up to **100 concurrent sessions per IP** until that IP reaches **50 GB in a billing cycle**, after
which it drops to **10 concurrent sessions per IP** for the rest of the cycle. Usage is tracked
automatically and you are emailed at 80% and 100% of the allowance.

### Can I choose a country?

Yes. The pool covers 195 countries, with city and state-level targeting on datacenter, ISP and
residential proxies.

### Why do my requests still get blocked?

Datacenter IPs are identifiable as such, and some sites block the whole category regardless of
behaviour. Residential proxies, which use real consumer IP addresses, get through where datacenter
IPs cannot.

## Learn more

- [Datacenter Proxies documentation](https://developers.oxylabs.io/products/proxies/datacenter-proxies?utm_source=github&utm_medium=referral&utm_content=free-proxy-list&groupid=877)
- [Fair usage policy](https://developers.oxylabs.io/products/proxies/datacenter-proxies/fair-usage-policy?utm_source=github&utm_medium=referral&utm_content=free-proxy-list&groupid=877)
- [Oxylabs integrations](https://oxylabs.io/resources/integrations?utm_source=github&utm_medium=referral&utm_content=free-proxy-list&groupid=877)
- [Oxy Proxy Manager for Chrome](https://oxylabs.io/products/chrome-proxy-extension?utm_source=github&utm_medium=referral&utm_content=free-proxy-list&groupid=877)

Related repositories: [Rotating Proxies With Python](https://github.com/oxylabs/Rotating-Proxies-With-Python), [Rotating Proxies With JavaScript](https://github.com/oxylabs/rotating-proxies-javascript), [cURL With Proxy](https://github.com/oxylabs/curl-with-proxy), [Proxy Integration With Python Requests](https://github.com/oxylabs/integration-python-requests), [Proxy Integrations](https://github.com/oxylabs/proxy-integrations)

## Contacts

If you have questions or need support, reach out to us at support@oxylabs.io, or through live chat, accessible via [Oxylabs Dashboard](https://dashboard.oxylabs.io/en/?utm_source=github&utm_medium=referral&utm_content=free-proxy-list&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). For enterprise-related inquiries, contact your dedicated account manager.
