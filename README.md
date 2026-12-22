# CTF TLS Test

An example of hosting several CTF challenges behind TLS on a single IP address and port. [Envoy](https://www.envoyproxy.io/) terminates TLS on port 443 and uses the server name (SNI) in the TLS handshake to choose which challenge to forward the connection to. It forwards plain TCP, so this works for both web challenges and `ncat`-style pwn challenges.

This was a short experiment from November 2024. The infrastructure has been shut down, so the domains below no longer resolve.

- [terraform/](terraform/) - The server, network and firewall in Google Cloud, plus DNS in Google Cloud and Cloudflare
- [ansible/](ansible/) - Requests certificates with certbot, installs Envoy and Docker, and starts the challenges. The routing is in [envoy.yml](ansible/roles/envoy/files/envoy.yml)
- [challenges/](challenges/) - Two minimal challenges, one web and one pwn

## GCP Notes
```
gcloud init
gcloud auth application-default login
gcloud config set project ctf-tls-test
gcloud config set compute/zone europe-north1-a
```

## Result

```
$ host chall2.ctftest1.zetatwo.dev
chall2.ctftest1.zetatwo.dev has address 34.88.159.215
$ host chall1.ctftest1.zetatwo.dev
chall1.ctftest1.zetatwo.dev has address 34.88.159.215
$ ncat --ssl-verify chall2.ctftest1.zetatwo.dev 443
Hello pwn!
$ curl https://chall1.ctftest1.zetatwo.dev
...
<p><em>Thank you for using nginx.</em></p>
...
```

## License

Licensed under the [Apache License 2.0](LICENSE).
