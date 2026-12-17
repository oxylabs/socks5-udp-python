# Oxylabs SOCKS5 UDP sample with Python

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=socks5-udp-python&utm_campaign=banner&groupid=877)

<a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=socks5-udp-python&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/🚀_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
<a href="https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=socks5-udp-python&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📚_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
<a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=socks5-udp-python&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📊_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
<a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/💬_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
<a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/▶️_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>

- [What is SOCKS5 UDP?](#what-is-socks5-udp)
- [Requirements and usage](#requirements-and-usage)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is SOCKS5 UDP?

Most proxy traffic is TCP: the client opens a connection through the proxy and the proxy forwards the stream. UDP has no connection to forward, so SOCKS5 handles it differently — the client issues a `UDP ASSOCIATE` command on a TCP control connection, the proxy answers with the address of a UDP relay, and every datagram is then sent to that relay with a small SOCKS5 header in front of it naming the real target.

That is what makes DNS, QUIC, WebRTC, SIP and game protocols proxyable at all. The TCP control connection stays open for the lifetime of the association: close it and the relay is torn down.

This sample does exactly that in Python with PySocks. It sends a datagram through the Oxylabs SOCKS UDP entry point, `socks.pr.oxylabs.io:7777`, to a UDP echo server and prints what comes back — enough to confirm credentials, connectivity and firewall rules before building anything on top.

## Requirements and usage

This is a basic example of how to send a UDP datagram over SOCKS5 UDP proxy to a UDP listening server.

Tested with Python 3.8 and PySocks 1.7.1.

Install required module:
```
pip install pysocks
```

Usage:
```
python3 udp_sample.py [-h] -u USERNAME -p PASSWORD [-pu PROXY_URL] [-pp PROXY_PORT] [-t TARGET] [-tp TARGET_PORT] [-rdns REMOTE_DNS] [-c CONTENT]

e.g.
python3 udp_sample.py -u john_proxyuser -p SomeSecurePassword$42
python3 udp_sample.py -pu socks.pr.oxylabs.io -pp 7777 -rdns false -t echo-udp.oxylabs.io -tp 42000  -u john_proxyuser -p SomeSecurePassword$42 -c "Well, hello there!"
```

Arguments:
```
  -h, --help            show this help message and exit
  -u USERNAME, --username USERNAME
                        Proxy username (default: None)
  -p PASSWORD, --password PASSWORD
                        Proxy password (default: None)
  -pu PROXY_URL, --proxy_url PROXY_URL
                        Proxy URL (default: socks.pr.oxylabs.io)
  -pp PROXY_PORT, --proxy_port PROXY_PORT
                        Proxy port (default: 7777)
  -t TARGET, --target TARGET
                        Target (URL or IP) (default: echo-udp.oxylabs.io)
  -tp TARGET_PORT, --target_port TARGET_PORT
                        Target port (default: 42000)
  -rdns REMOTE_DNS, --remote_dns REMOTE_DNS
                        Resolve DNS remotely (default: True)
  -c CONTENT, --content CONTENT
                        UDP datagram content to send (default: Hello UDP!)
```

## Practical use cases

| Use case | What the sample shows |
| --- | --- |
| Checking UDP connectivity | One datagram to `echo-udp.oxylabs.io:42000`, and the reply |
| Authenticating | `-u` and `-p` with your proxy username and password |
| Choosing the entry point | `-pu` and `-pp`, defaulting to `socks.pr.oxylabs.io:7777` |
| Remote vs local DNS | `-rdns` to resolve the target at the proxy or on your side |
| Sending your own payload | `-c` with arbitrary datagram content |
| Testing another target | `-t` and `-tp` for any UDP listener you control |

## Why choose Oxylabs?

- **One of the largest proxy pools on the market:** 175M+ residential IPs across 195 countries, with country, city, state, ZIP, ASN and coordinate-level targeting.
- **Protocols you already use:** HTTP, HTTPS, SOCKS5 over TCP and UDP, and HTTP/3 over MASQUE, authenticated with a username and password or by whitelisting your IP.
- **Stability you can plan around:** an average 99.95% success rate on residential traffic, with 24/7 system maintenance by in-house engineers.
- **Ethically sourced:** the residential pool is built from informed, consenting participants, and Oxylabs is a founding member of the Ethical Web Data Collection Initiative.
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### What do I need installed?

Python 3 and PySocks (`pip install pysocks`). The sample was written against Python 3.8 and PySocks 1.7.1.

### Which entry point handles UDP?

`socks.pr.oxylabs.io:7777` — a dedicated SOCKS UDP entry point. Standard web requests over SOCKS TCP use `socks5h://pr.oxylabs.io:7777` instead.

### What is the difference between `socks5` and `socks5h`?

`socks5h` sends the hostname to the proxy and lets the exit node resolve it; `socks5` resolves it on your side and sends an IP. For proxying you almost always want `socks5h`.

### Can I select a country with SOCKS5?

Not with a country-specific entry point — SOCKS5 does not support them. Use the username-based location parameters instead, for example `customer-USERNAME-cc-FR`.

### Are there restricted targets?

Google is a restricted target over UDP connections. The [documentation](https://developers.oxylabs.io/products/proxies/residential-proxies/protocols?utm_source=github&utm_medium=referral&utm_content=socks5-udp-python&groupid=877) lists the current restrictions.

## Learn more

- [socks5-udp-golang](https://github.com/oxylabs/socks5-udp-golang) — the same example in Go
- [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=socks5-udp-python&groupid=877) — the pool behind these entry points
- [Protocols documentation](https://developers.oxylabs.io/products/proxies/residential-proxies/protocols?utm_source=github&utm_medium=referral&utm_content=socks5-udp-python&groupid=877) — HTTP, HTTPS, SOCKS5 over TCP and UDP, and MASQUE
- [Session control](https://developers.oxylabs.io/products/proxies/residential-proxies/session-control?utm_source=github&utm_medium=referral&utm_content=socks5-udp-python&groupid=877) — sticky sessions and rotation
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=socks5-udp-python&groupid=877)
- [Web scraping tutorials](https://github.com/oxylabs/web-scraping-tutorials) — the full index of Oxylabs tutorial repositories

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=socks5-udp-python&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
